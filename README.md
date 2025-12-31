# sales-analytics-system
Sales analytics system for file handling, API integration, and reporting
from __future__ import annotations
from typing import List, Dict, Any
from collections import defaultdict

def sales_summary(rows: List[Dict[str, Any]]) -> Dict[str, Any]:
    """
    Computes total revenue, total quantity, average order value (row-level),
    unique products, and per-product stats.
    """
    total_revenue = 0.0
    total_qty = 0
    products = set()
    per_product = defaultdict(lambda: {"revenue": 0.0, "quantity": 0, "name": ""})

    for r in rows:
        line_revenue = r["quantity"] * r["unit_price"]
        total_revenue += line_revenue
        total_qty += r["quantity"]
        products.add(r["product_id"])
        p = per_product[r["product_id"]]
        p["revenue"] += line_revenue
        p["quantity"] += r["quantity"]
        p["name"] = r["product_name"]

    avg_order_value = (total_revenue / len(rows)) if rows else 0.0

    return {
        "total_revenue": round(total_revenue, 2),
        "total_quantity": total_qty,
        "unique_products": len(products),
        "avg_order_value": round(avg_order_value, 2),
        "per_product": {k: {"name": v["name"],
                            "revenue": round(v["revenue"], 2),
                            "quantity": v["quantity"]} for k, v in per_product.items()}
    }

def date_based_analysis(rows: List[Dict[str, Any]]) -> Dict[str, Any]:
    """
    Daily revenue trend and peak day by revenue.
    """
    daily = defaultdict(lambda: {"revenue": 0.0, "quantity": 0, "orders": 0})
    for r in rows:
        d = r["date"]
        rev = r["quantity"] * r["unit_price"]
        daily[d]["revenue"] += rev
        daily[d]["quantity"] += r["quantity"]
        daily[d]["orders"] += 1

    peak_day = None
    peak_revenue = -1.0
    for d, stats in daily.items():
        if stats["revenue"] > peak_revenue:
            peak_revenue = stats["revenue"]
            peak_day = d

    return {
        "daily_trend": {d: {"revenue": round(s["revenue"], 2),
                            "quantity": s["quantity"],
                            "orders": s["orders"]} for d, s in sorted(daily.items())},
        "peak_day": peak_day,
        "peak_revenue": round(peak_revenue, 2) if peak_day else 0.0
    }

def product_performance(rows: List[Dict[str, Any]], threshold_qty: int = 2) -> Dict[str, Any]:
    """
    Identify low performers by quantity threshold.
    """
    from collections import Counter
    qty_by_product = Counter()
    name_by_product = {}
    for r in rows:
        qty_by_product[r["product_id"]] += r["quantity"]
        name_by_product[r["product_id"]] = r["product_name"]

    low = [{
        "product_id": pid,
        "product_name": name_by_product.get(pid, ""),
        "total_quantity": qty
    } for pid, qty in qty_by_product.items() if qty <= threshold_qty]

    return {"low_performers": sorted(low, key=lambda x: x["total_quantity"])}
