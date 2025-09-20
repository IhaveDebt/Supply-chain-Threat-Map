"""
Supply-chain Threat Map
Single-file program demonstrating ingestion and analysis of package dependency graphs.
"""

import psycopg
import networkx as nx
import pandas as pd

DB_URL = "postgresql://postgres:postgres@localhost:5432/supply_chain_db"

SAMPLE_PACKAGES = [
    {"name":"packageA","deps":["packageB","packageC"]},
    {"name":"packageB","deps":["packageD"]},
    {"name":"packageC","deps":[]},
    {"name":"packageD","deps":[]}
]

def init_db():
    with psycopg.connect(DB_URL, autocommit=True) as conn:
        with conn.cursor() as cur:
            cur.execute("""
            CREATE TABLE IF NOT EXISTS packages (
                name TEXT PRIMARY KEY,
                deps JSONB
            );
            """)

def ingest_packages(packages):
    with psycopg.connect(DB_URL, autocommit=True) as conn:
        with conn.cursor() as cur:
            for pkg in packages:
                cur.execute("""
                INSERT INTO packages (name,deps) VALUES (%s,%s)
                ON CONFLICT (name) DO UPDATE SET deps=%s
                """, (pkg["name"], str(pkg["deps"]), str(pkg["deps"])))
    print(f"Ingested {len(packages)} packages.")

def build_graph():
    G = nx.DiGraph()
    with psycopg.connect(DB_URL) as conn:
        df = pd.read_sql("SELECT name,deps FROM packages", conn)
        for _, row in df.iterrows():
            G.add_node(row["name"])
            for dep in eval(row["deps"]):
                G.add_edge(row["name"], dep)
    return G

def compute_blast_radius(G, pkg_name):
    descendants = nx.descendants(G, pkg_name)
    print(f"Blast radius for {pkg_name}: {len(descendants)} affected packages -> {descendants}")

if __name__ == "__main__":
    init_db()
    ingest_packages(SAMPLE_PACKAGES)
    G = build_graph()
    print("Dependency Graph Nodes:", list(G.nodes))
    compute_blast_radius(G, "packageA")
