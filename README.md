"""
NexusAgent v3 — APEX EDITION
═════════════════════════════════════════════════════════════════
Upgrade dari v2:
  ✦ Akses internet penuh  (DuckDuckGo Search + Web Fetch)
  ✦ Fact-Checker Engine   (verifikasi & koreksi otomatis)
  ✦ IQ-250 Reasoning Mode (multi-perspektif, falsifikasi aktif)
  ✦ Source credibility scoring (hitung kepercayaan sumber)
  ✦ Claim extraction + contradiction detection
  ✦ Wikipedia fast-lookup
  ✦ Deep chain-of-thought dengan self-correction loop
  ✦ Semua fitur v2 tetap ada (memory, calc, python sandbox, retry)

Requirements: Python 3.10+, stdlib only. Tidak perlu pip install.

Quick start:
  export ANTHROPIC_API_KEY=sk-ant-...
  python nexus_agent_v3.py

"""

from __future__ import annotations

import contextlib
import html
import io
import json
import os
import re
import sqlite3
import time
import traceback
import urllib.error
import urllib.parse
import urllib.request
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import Any, Callable, Dict, List, Optional, Tuple


# ═══════════════════════════════════════════════════════════════════════════
# UTILS
# ═══════════════════════════════════════════════════════════════════════════

def _now() -> str:
    return datetime.now(timezone.utc).isoformat()

def _truncate(text: str, n: int = 2000) -> str:
    return text if len(text) <= n else text[:n] + f"… [truncated {len(text)-n} chars]"

def _strip_html(raw: str) -> str:
    """Remove HTML tags and decode entities."""
    clean = re.sub(r"<[^>]+>", " ", raw)
    clean = html.unescape(clean)
    return re.sub(r"\s+", " ", clean).strip()

def _fetch_url(url: str, timeout: int = 12) -> str:
    """
    Fetch a URL and return raw text (up to 50KB).
    Returns error string on failure.
    """
    try:
        req = urllib.request.Request(
            url,
            headers={
                "User-Agent": (
                    "Mozilla/5.0 (compatible; NexusAgent/3.0; "
                    "+https://github.com/nexusagent)"
                ),
                "Accept": "text/html,application/xhtml+xml,text/plain",
            },
        )
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            raw = resp.read(51200)  # max 50KB
            charset = "utf-8"
            ct = resp.headers.get_content_charset()
            if ct:
                charset = ct
            return raw.decode(charset, errors="replace")
    except Exception as exc:
        return f"[fetch error: {exc}]"


# ═══════════════════════════════════════════════════════════════════════════
# INTERNET TOOLS
# ═══════════════════════════════════════════════════════════════════════════

class InternetTools:
    """
    Kumpulan alat akses internet.
    Semua menggunakan stdlib (tidak perlu pip).
    """

    # ── DuckDuckGo Instant Answer API ─────────────────────────────────────

    @staticmethod
    def ddg_instant(query: str) -> Dict[str, Any]:
        """
        DuckDuckGo Instant Answer API (JSON endpoint).
        Gratis, tanpa API key.
        """
        url = (
            "https://api.duckduckgo.com/?q="
            + urllib.parse.quote_plus(query)
            + "&format=json&no_html=1&skip_disambig=1"
        )
        raw = _fetch_url(url)
        if raw.startswith("[fetch error"):
            return {"error": raw}
        try:
            return json.loads(raw)
        except json.JSONDecodeError:
            return {"error": "JSON parse failed", "raw": raw[:500]}

    @staticmethod
    def ddg_search(query: str, max_results: int = 6) -> List[Dict[str, str]]:
        """
        DuckDuckGo HTML search scraping.
        Returns list of {title, url, snippet}.
        """
        url = (
            "https://html.duckduckgo.com/html/?q="
            + urllib.parse.quote_plus(query)
        )
        raw = _fetch_url(url)
        if raw.startswith("[fetch error"):
            return [{"error": raw}]

        results = []
        # Extract result blocks via regex on DDG HTML
        blocks = re.findall(
            r'class="result__title".*?href="([^"]+)"[^>]*>([^<]+).*?'
            r'class="result__snippet"[^>]*>(.*?)</a>',
            raw, re.S
        )
        for href, title, snippet in blocks[:max_results]:
            # DDG redirects through /l/?kh=-1&uddg=...
            m = re.search(r"uddg=([^&\"]+)", href)
            final_url = urllib.parse.unquote(m.group(1)) if m else href
            results.append({
                "title":   _strip_html(title),
                "url":     final_url,
                "snippet": _strip_html(snippet),
            })

        # Fallback: try Instant Answer API results
        if not results:
            data = InternetTools.ddg_instant(query)
            for item in data.get("RelatedTopics", [])[:max_results]:
                if isinstance(item, dict) and item.get("FirstURL"):
                    results.append({
                        "title":   item.get("Text", "")[:80],
                        "url":     item.get("FirstURL", ""),
                        "snippet": item.get("Text", ""),
                    })

        return results or [{"error": "No results found."}]

    @staticmethod
    def fetch_page(url: str) -> str:
        """
        Fetch and extract readable text from a web page.
        """
        raw = _fetch_url(url)
        if raw.startswith("[fetch error"):
            return raw

        # Extract <main>, <article>, or <body> content
        for tag in ["main", "article", "body"]:
            m = re.search(rf"<{tag}[^>]*>(.*?)</{tag}>", raw, re.S | re.I)
            if m:
                text = _strip_html(m.group(1))
                # Remove nav/footer noise
                text = re.sub(r"(Navigation|Menu|Footer|Copyright|Cookie).*", "", text, flags=re.I)
                return _truncate(text, 3000)

        return _truncate(_strip_html(raw), 3000)

    @staticmethod
    def wikipedia_summary(topic: str, sentences: int = 5) -> str:
        """
        Wikipedia REST API — returns plain text summary.
        """
        title = urllib.parse.quote(topic.replace(" ", "_"))
        url   = f"https://en.wikipedia.org/api/rest_v1/page/summary/{title}"
        raw   = _fetch_url(url)
        if raw.startswith("[fetch error"):
            # Try Indonesian Wikipedia
            url = f"https://id.wikipedia.org/api/rest_v1/page/summary/{title}"
            raw = _fetch_url(url)
        if raw.startswith("[fetch error"):
            return raw
        try:
            data    = json.loads(raw)
            extract = data.get("extract", "")
            # Return first N sentences
            sents   = re.split(r"(?<=[.!?])\s+", extract)
            return " ".join(sents[:sentences])
        except Exception as exc:
            return f"[wikipedia error: {exc}]"


# ═══════════════════════════════════════════════════════════════════════════
# FACT-CHECKER ENGINE
# ═══════════════════════════════════════════════════════════════════════════

@dataclass
class Claim:
    text: str
    verdict: str        # "verified" | "false" | "unverifiable" | "uncertain"
    confidence: float   # 0.0 – 1.0
    correction: str     # Empty if correct
    sources: List[str]  # URLs yang digunakan


@dataclass
class FactCheckReport:
    original: str
    claims: List[Claim]
    overall_trust: float
    corrected_text: str
    summary: str


class FactCheckerEngine:
    """
    Memverifikasi klaim dalam teks dengan cara:
    1. Ekstrak klaim-klaim yang dapat diverifikasi
    2. Cari di internet untuk setiap klaim
    3. Bandingkan dengan sumber
    4. Hasilkan laporan + teks yang sudah dikoreksi
    """

    # Pola klaim yang sering salah — mudah diverifikasi
    VERIFIABLE_PATTERNS = [
        r"\b\d{4}\b",                          # tahun
        r"\b\d+[\.,]\d+\s*(juta|miliar|triliun|million|billion)\b",  # angka besar
        r"\b(adalah|merupakan|lahir|meninggal|ditemukan|didirikan)\b",  # fakta
        r"\b(terbesar|terkecil|pertama|terakhir|tertinggi|tercepat)\b", # superlatif
    ]

    def __init__(self, internet: InternetTools):
        self.internet = internet
        self._cache: Dict[str, str] = {}

    def _web_evidence(self, claim_text: str) -> Tuple[str, List[str]]:
        """Cari bukti di internet untuk sebuah klaim."""
        results = self.internet.ddg_search(claim_text, max_results=3)
        snippets, urls = [], []
        for r in results:
            if "error" not in r:
                snippets.append(r.get("snippet", ""))
                urls.append(r.get("url", ""))
        evidence = " | ".join(snippets[:3])
        return evidence[:800], urls

    def extract_claims(self, text: str) -> List[str]:
        """
        Ekstrak kalimat-kalimat yang berisi klaim yang bisa diverifikasi.
        """
        sentences = re.split(r"(?<=[.!?])\s+", text.strip())
        claims = []
        for s in sentences:
            if len(s) < 15:
                continue
            score = sum(
                1 for p in self.VERIFIABLE_PATTERNS
                if re.search(p, s, re.I)
            )
            if score >= 1:
                claims.append(s.strip())
        return claims[:6]  # Batasi 6 klaim teratas

    def check_claim_simple(self, claim: str) -> Claim:
        """
        Verifikasi satu klaim menggunakan pencarian web sederhana.
        Tanpa LLM — murni heuristik berbasis pencarian.
        """
        evidence, urls = self._web_evidence(claim)
        if not evidence or evidence.startswith("[fetch"):
            return Claim(
                text=claim,
                verdict="unverifiable",
                confidence=0.3,
                correction="",
                sources=[],
            )

        claim_lower    = claim.lower()
        evidence_lower = evidence.lower()

        # Hitung kata kunci yang overlap
        claim_words    = set(re.findall(r"\b\w{4,}\b", claim_lower))
        evidence_words = set(re.findall(r"\b\w{4,}\b", evidence_lower))
        overlap = len(claim_words & evidence_words)
        ratio   = overlap / max(len(claim_words), 1)

        if ratio >= 0.45:
            verdict    = "verified"
            confidence = min(0.5 + ratio, 0.92)
            correction = ""
        elif ratio >= 0.20:
            verdict    = "uncertain"
            confidence = 0.4
            correction = (
                f"Perlu verifikasi lebih lanjut. "
                f"Bukti dari web hanya sebagian mendukung klaim ini. "
                f"Sumber mengatakan: {evidence[:200]}"
            )
        else:
            verdict    = "false"
            confidence = max(0.15, 0.5 - ratio)
            correction = (
                f"Klaim ini mungkin tidak akurat. "
                f"Berdasarkan pencarian web: {evidence[:200]}"
            )

        return Claim(
            text=claim,
            verdict=verdict,
            confidence=confidence,
            correction=correction,
            sources=urls,
        )

    def check_text(self, text: str) -> FactCheckReport:
        """
        Periksa seluruh teks. Hasilkan laporan komprehensif.
        """
        claims_text = self.extract_claims(text)
        checked_claims: List[Claim] = []

        for ct in claims_text:
            c = self.check_claim_simple(ct)
            checked_claims.append(c)

        if not checked_claims:
            return FactCheckReport(
                original=text,
                claims=[],
                overall_trust=0.7,
                corrected_text=text,
                summary="Tidak ada klaim yang dapat diverifikasi secara otomatis.",
            )

        # Hitung skor kepercayaan keseluruhan
        verdict_scores = {"verified": 1.0, "uncertain": 0.5, "unverifiable": 0.6, "false": 0.0}
        trust = sum(verdict_scores[c.verdict] * c.confidence for c in checked_claims)
        trust /= len(checked_claims)

        # Buat teks yang sudah dikoreksi
        corrected = text
        corrections_applied = []
        for c in checked_claims:
            if c.verdict == "false" and c.correction:
                corrections_applied.append(f"⚠ [{c.verdict.upper()}] \"{c.text[:80]}\" → {c.correction}")

        if corrections_applied:
            corrected += "\n\n[KOREKSI OTOMATIS]\n" + "\n".join(corrections_applied)

        # Ringkasan
        n_verified = sum(1 for c in checked_claims if c.verdict == "verified")
        n_false    = sum(1 for c in checked_claims if c.verdict == "false")
        n_uncertain = sum(1 for c in checked_claims if c.verdict == "uncertain")
        summary = (
            f"Dari {len(checked_claims)} klaim diperiksa: "
            f"{n_verified} terverifikasi, {n_false} kemungkinan salah, "
            f"{n_uncertain} tidak pasti. "
            f"Skor kepercayaan: {trust:.0%}."
        )

        return FactCheckReport(
            original=text,
            claims=checked_claims,
            overall_trust=trust,
            corrected_text=corrected,
            summary=summary,
        )


# ═══════════════════════════════════════════════════════════════════════════
# MEMORY — SQLite + FTS5 (identik dengan v2)
# ═══════════════════════════════════════════════════════════════════════════

@dataclass
class Memory:
    id: int
    ts: str
    kind: str
    content: str
    score: float


class MemoryStore:
    def __init__(self, db_path: str = "nexus_v3.sqlite3"):
        self.db_path = db_path
        self._fts5 = False
        self._persistent: Optional[sqlite3.Connection] = None
        if db_path == ":memory:":
            self._persistent = sqlite3.connect(":memory:", check_same_thread=False)
            self._persistent.row_factory = sqlite3.Row
        self._init_db()

    def _conn(self) -> sqlite3.Connection:
        if self._persistent is not None:
            return self._persistent
        conn = sqlite3.connect(self.db_path)
        conn.row_factory = sqlite3.Row
        return conn

    def _init_db(self):
        with self._conn() as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS memories (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    ts TEXT NOT NULL, kind TEXT NOT NULL,
                    content TEXT NOT NULL, score REAL NOT NULL DEFAULT 0.5
                )
            """)
            try:
                conn.execute("""
                    CREATE VIRTUAL TABLE IF NOT EXISTS memories_fts
                    USING fts5(kind, content, content=memories, content_rowid=id)
                """)
                conn.execute("INSERT INTO memories_fts(memories_fts) VALUES('rebuild')")
                self._fts5 = True
            except sqlite3.OperationalError:
                pass
            conn.commit()

    def add(self, kind: str, content: str, score: float = 0.5) -> int:
        with self._conn() as conn:
            cur = conn.execute(
                "INSERT INTO memories (ts, kind, content, score) VALUES (?, ?, ?, ?)",
                (_now(), kind, content, score),
            )
            rid = cur.lastrowid
            if self._fts5:
                conn.execute("INSERT INTO memories_fts(rowid, kind, content) VALUES (?, ?, ?)",
                             (rid, kind, content))
            conn.commit()
        return rid

    def search(self, query: str, limit: int = 6) -> List[Memory]:
        tokens = [t.lower() for t in re.findall(r"\w+", query) if len(t) > 2]
        if not tokens:
            return []
        with self._conn() as conn:
            if self._fts5:
                rows = conn.execute("""
                    SELECT m.id, m.ts, m.kind, m.content, m.score
                    FROM memories_fts
                    JOIN memories m ON m.id = memories_fts.rowid
                    WHERE memories_fts MATCH ?
                    ORDER BY bm25(memories_fts), m.score DESC LIMIT ?
                """, (" OR ".join(tokens), limit)).fetchall()
            else:
                all_rows = conn.execute(
                    "SELECT id, ts, kind, content, score FROM memories ORDER BY id DESC LIMIT 500"
                ).fetchall()
                scored = []
                for row in all_rows:
                    text = f"{row['kind']} {row['content']}".lower()
                    hits = sum(1 for t in tokens if t in text)
                    if hits:
                        scored.append((hits + row["score"], row))
                scored.sort(key=lambda x: x[0], reverse=True)
                rows = [r for _, r in scored[:limit]]
        return [Memory(id=r["id"], ts=r["ts"], kind=r["kind"],
                       content=r["content"], score=r["score"]) for r in rows]

    def recent(self, limit: int = 10) -> List[Memory]:
        with self._conn() as conn:
            rows = conn.execute(
                "SELECT id, ts, kind, content, score FROM memories ORDER BY id DESC LIMIT ?",
                (limit,)).fetchall()
        return [Memory(**dict(r)) for r in rows]

    def delete(self, mid: int):
        with self._conn() as conn:
            conn.execute("DELETE FROM memories WHERE id = ?", (mid,))
            if self._fts5:
                conn.execute("DELETE FROM memories_fts WHERE rowid = ?", (mid,))
            conn.commit()

    def stats(self) -> Dict[str, Any]:
        with self._conn() as conn:
            total  = conn.execute("SELECT COUNT(*) FROM memories").fetchone()[0]
            by_kind = conn.execute(
                "SELECT kind, COUNT(*) n FROM memories GROUP BY kind ORDER BY n DESC"
            ).fetchall()
        return {
            "total": total,
            "by_kind": {r["kind"]: r["n"] for r in by_kind},
            "fts5_enabled": self._fts5,
            "db_path": self.db_path,
        }


# ═══════════════════════════════════════════════════════════════════════════
# TOOL REGISTRY
# ═══════════════════════════════════════════════════════════════════════════

@dataclass
class ToolSpec:
    name: str
    description: str
    param_hint: str
    fn: Callable[[str], str]


class ToolRegistry:
    def __init__(self):
        self._tools: Dict[str, ToolSpec] = {}

    def register(self, name: str, description: str, param_hint: str):
        def decorator(fn):
            self._tools[name] = ToolSpec(name, description, param_hint, fn)
            return fn
        return decorator

    def call(self, name: str, input_str: str) -> str:
        spec = self._tools.get(name)
        if not spec:
            return f"Error: alat '{name}' tidak ditemukan. Tersedia: {', '.join(self._tools)}"
        try:
            return spec.fn(input_str)
        except Exception as exc:
            return f"Alat '{name}' error: {exc}"

    def schema_text(self) -> str:
        return "\n".join(
            f"  • {t.name}: {t.description}. Input: {t.param_hint}"
            for t in self._tools.values()
        )

    def __contains__(self, name): return name in self._tools
    def __len__(self): return len(self._tools)


# ═══════════════════════════════════════════════════════════════════════════
# LLM PROVIDERS
# ═══════════════════════════════════════════════════════════════════════════

@dataclass
class LLMMessage:
    role: str
    content: str


class LLMProvider:
    def complete(self, messages: List[LLMMessage], system: str) -> str:
        raise NotImplementedError


class AnthropicProvider(LLMProvider):
    def __init__(self, model: str = "claude-sonnet-4-6",
                 max_tokens: int = 4096, max_retries: int = 3, retry_base: float = 1.5):
        self.model       = model
        self.max_tokens  = max_tokens
        self.max_retries = max_retries
        self.retry_base  = retry_base
        self.api_key     = os.environ.get("ANTHROPIC_API_KEY", "")
        if not self.api_key:
            raise EnvironmentError("ANTHROPIC_API_KEY tidak di-set.")

    def complete(self, messages: List[LLMMessage], system: str) -> str:
        payload = json.dumps({
            "model":      self.model,
            "max_tokens": self.max_tokens,
            "sys
