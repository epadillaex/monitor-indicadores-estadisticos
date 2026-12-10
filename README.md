# Statistical Indicators Monitoring

Automated monitoring system for statistical indicators published by public data sources, including ISTAC and OBECAN (Canary Islands).

## Overview

This project monitors selected statistical indicators and detects when new information becomes available.

The application periodically checks public statistical data sources, compares the latest available information against previously stored results, and generates notifications when updates are detected.

## Data Sources

- **ISTAC:** Statistical information published by the Canary Islands Institute of Statistics.
- **OBECAN:** Employment and labour market statistics published by the Canary Islands Observatory of Employment.

## Main Features

- Automated monitoring of selected statistical indicators.
- Source-specific data retrieval.
- Detection of updated publication dates and newly available monthly periods.
- Persistent state tracking to avoid duplicate notifications.
- Automated email notifications when relevant updates are detected.
- Configurable monitoring frequency.

## Technology Stack

- Python
- Pandas / OpenPyXL
- Web scraping and HTTP requests
- JSON-based state persistence
- Amazon Simple Email Service (planned email delivery integration)

## Email Notifications

The application is designed to send transactional notifications exclusively to predefined recipients when new statistical information becomes available.

It does not send marketing emails, newsletters, or unsolicited messages.

## Purpose

The purpose of this project is to automate the monitoring of public statistical information and reduce the need for manual checks across multiple data sources.

The system is intended for informational and operational notifications only.
