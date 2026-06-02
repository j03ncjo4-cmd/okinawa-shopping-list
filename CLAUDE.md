# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file static HTML project: a Japan travel shopping list (`OKINAWA_shopping_list.html`) written in Traditional Chinese (zh-TW). It displays product recommendations across four categories (cosmetics/skincare, pharmacy/health, baby products, electronics/souvenirs) with product images loaded from local `image_*.png` files.

## Structure

- `OKINAWA_shopping_list.html` — the entire app: self-contained HTML with embedded CSS, no JavaScript
- `image_*.png` — product reference images referenced by the HTML

## Development

Open `OKINAWA_shopping_list.html` directly in a browser — no build step, no server needed.

To add a new product section, follow the existing pattern:
1. Add an `<h3>` heading inside the relevant `<h2>` category
2. Add a `<ul>` with `<li>` entries using `<strong>` for product names
3. Add an `<div class="image-group">` with `<img>` tags pointing to local image files
4. Use `<div class="warning">` for purchase cautions (price differences, stock warnings)
