import os
import time
import xml.etree.ElementTree as ET
import requests

DISCORD_WEBHOOK_URL = os.environ["DISCORD_WEBHOOK_URL"]
ESEARCH_URL = "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi"
EFETCH_URL = "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi"
MAX_RESULTS_PER_TERM = 10


def load_terms(filepath="terms.txt"):
    with open(filepath, "r", encoding="utf-8") as f:
        return [
            line.strip()
            for line in f
            if line.strip() and not line.strip().startswith("#")
        ]


def search_pubmed(term):
    params = {
        "db": "pubmed",
        "term": term,
        "reldate": 1,       # Last 1 day (24 hours)
        "datetype": "edat", # Entrez date (when added to PubMed)
        "retmax": MAX_RESULTS_PER_TERM,
        "retmode": "json",
    }
    resp = requests.get(ESEARCH_URL, params=params, timeout=15)
    resp.raise_for_status()
    return resp.json().get("esearchresult", {}).get("idlist", [])


def fetch_details(pmids):
    if not pmids:
        return []
    params = {
        "db": "pubmed",
        "id": ",".join(pmids),
        "retmode": "xml",
    }
    resp = requests.get(EFETCH_URL, params=params, timeout=20)
    resp.raise_for_status()

    root = ET.fromstring(resp.content)
    articles = []

    for article in root.findall(".//PubmedArticle"):
        pmid = article.findtext(".//MedlineCitation/PMID", default="").strip()
        title = "".join(article.find(".//ArticleTitle").itertext()).strip() if article.find(".//ArticleTitle") is not None else "No title"
        journal = article.findtext(".//Journal/Title", default="Unknown Journal").strip()

        abstract_parts = [
            "".join(elem.itertext()).strip()
            for elem in article.findall(".//Abstract/AbstractText")
        ]
        abstract = " ".join(abstract_parts) if abstract_parts else "No abstract available."
        if len(abstract) > 600:
            abstract = abstract[:597] + "..."

        articles.append({
            "pmid": pmid,
            "title": title[:256],  # Discord embed title limit
            "journal": journal,
            "abstract": abstract,
            "url": f"https://pubmed.ncbi.nlm.nih.gov/{pmid}/",
        })

    return articles


def send_to_discord(term, articles):
    if not articles:
        return

    # Discord allows up to 10 embeds per webhook message
    for i in range(0, len(articles), 10):
        batch = articles[i : i + 10]
        embeds = [
            {
                "title": a["title"],
                "url": a["url"],
                "description": a["abstract"],
                "color": 0x2B6CB0,
                "footer": {"text": f"{a['journal']} • PMID: {a['pmid']}"},
            }
            for a in batch
        ]
        payload = {
            "content": f"**PubMed Daily Digest — `{term}`** ({len(articles)} new)" if i == 0 else None,
            "embeds": embeds,
        }
        resp = requests.post(DISCORD_WEBHOOK_URL, json=payload, timeout=15)
        resp.raise_for_status()
        time.sleep(1)  # Avoid Discord webhook rate limits


def main():
    terms = load_terms()
    seen_pmids = set()
    total_sent = 0

    for term in terms:
        pmids = search_pubmed(term)
        time.sleep(0.4)  # Stay under NCBI's 3 requests/sec limit

        new_pmids = [p for p in pmids if p not in seen_pmids]
        seen_pmids.update(new_pmids)

        if not new_pmids:
            continue

        articles = fetch_details(new_pmids)
        time.sleep(0.4)

        send_to_discord(term, articles)
        total_sent += len(articles)

    if total_sent == 0:
        requests.post(
            DISCORD_WEBHOOK_URL,
            json={"content": "No new PubMed articles found for your terms in the last 24 hours."},
            timeout=15,
        )


if __name__ == "__main__":
    main()
