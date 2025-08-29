# Project Guardian 2.0: Real-time PII Defense

This repository contains my solution for the **"Real-time PII Defense"** challenge, part of Project Guardian 2.0 for Flixkart. The task was to develop a system to accurately identify and redact Personally Identifiable Information (PII) from data streams to prevent security breaches and fraud.

## Challenge Overview

A recent security audit at Flixkart revealed a critical vulnerability: PII was being leaked through unmonitored logs and API endpoints. This solution addresses that gap by providing a Python-based PII detection and redaction tool, along with a proposal for its real-world deployment.

## Solution Components

1.  **PII Detector & Redactor (`detector_full_candidate_name.py`):** A Python script that processes a CSV file, identifies PII in each record based on strict definitions, redacts it, and flags the record.
2.  **Deployment Strategy (`DEPLOYMENT.md`):** A detailed proposal for deploying this solution in a production environment at scale, focusing on a **Sidecar Container** architecture within Kubernetes.

## PII Definitions & Logic

The solution adheres to the following rules:

*   **Standalone PII (List A):** Redacted immediately if found.
    *   Phone Number (10-digit)
    *   Aadhar Card Number (12-digit)
    *   Passport Number (Alphanumeric pattern)
    *   UPI ID (Contains '@')
*   **Combinatorial PII (List B):** Becomes PII only if **two or more** appear together in the same record.
    *   Name (Full name with space)
    *   Email Address
    *   Physical Address
    *   IP Address / Device ID
*   **Non-PII (List C):** Correctly ignored to avoid false positives.
    *   Single attributes from List B (e.g., a lone `email` or `first_name`)
    *   Transaction IDs, product descriptions, cities, etc.

## Features

*   **High Accuracy:** Uses a hybrid approach of regex pattern matching and combinatorial logic to minimize false positives/negatives.
*   **Context-Aware Redaction:** Redacts data based on its type (e.g., `98XXXXXX10` for phones, `a****a@domain.com` for emails).
*   **Efficient Processing:** Built with Python's standard libraries (`csv`, `json`, `re`) for low latency and easy execution.
*   **Clear Output:** Generates a new CSV file with a `redacted_data_json` column and an `is_pii` boolean flag for each record.

## Repository Structure
