# 🏎️ Race Condition in OWASP Juice Shop Feedback Form

This repository contains a Proof of Concept (PoC) for a Race Condition vulnerability found in the OWASP Juice Shop application.

## 🎯 Vulnerability Details

*   **Target Application:** OWASP Juice Shop
*   **Vulnerable Endpoint:** `POST /api/Feedbacks/`
*   **Vulnerability Type:** Race Condition (CWE-362)
*   **Severity:** 🟡 Medium
*   **OWASP Top 10:** A06:2025 – Insecure Design

## 📝 Description

The feedback submission endpoint lacks atomicity when checking rate limits or user restrictions. By sending multiple simultaneous requests using Burp Suite's Turbo Intruder (with 20 concurrent connections), the server processes all requests before the database state is updated, allowing an attacker to bypass limits and flood the database.
