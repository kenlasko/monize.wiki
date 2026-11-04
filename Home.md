# Monize Wiki

> [!IMPORTANT]
> **The Monize documentation is moving to [https://www.monize.net/docs](https://www.monize.net/docs).** This wiki will no longer be updated; please use the new site for the latest documentation.

Welcome to the Monize wiki -- your comprehensive guide to managing personal finances with Monize, a modern replacement for Microsoft Money.

![Monize Logo](images/monize-logo.png)
<!-- Screenshot: The Monize logo or application header -->

---

## Table of Contents

### Getting Started
- [Getting Started](Getting-Started) -- Installation, first-time setup, and initial configuration
- [Importing Transactions](Importing-Transactions) -- Importing CSV and OFX/QFX files from your bank
- [Importing from Quicken](Importing-from-Quicken) -- Complete migration guide from Quicken
- [Importing from Microsoft Money](Importing-from-Microsoft-Money) -- Complete migration guide from Microsoft Money, including direct `.mny` file import

### Core Features
- [Dashboard](Dashboard) -- Your financial overview at a glance
- [Accounts](Accounts) -- Managing bank accounts, credit cards, loans, and assets
- [Transactions](Transactions) -- Recording, searching, and managing transactions
- [Budgets](Budgets) -- Smart budget planning with auto-generation, velocity tracking, and alerts
- [Investments](Investments) -- Portfolio tracking, securities, and investment transactions
- [Bills and Deposits](Bills-and-Deposits) -- Scheduled and recurring transactions
- [Email Receipts](Email-Receipts) -- Read order confirmations from a Gmail, Microsoft 365 or any IMAP mailbox and turn them into itemized transactions
- [Warranties](Warranties) -- Track what you bought and when its warranty ends, with its receipt, manual, photos and claims, and a reminder before it expires

### Organization and Reporting
- [Categories and Payees](Categories-and-Payees) -- Organizing your financial data
- [Tags](Tags) -- Flexible cross-category labelling for transactions
- [Reports](Reports) -- Built-in and custom financial reports
- [Currency Management](Currency-Management) -- Multi-currency support and exchange rates

### AI
- [AI](AI) -- AI assistant, financial insights, and MCP integration

### Administration
- [Settings and Security](Settings-and-Security) -- User preferences, two-factor authentication, and security
- [Shared Access](Shared-Access) -- Grant scoped access to your accounts to family members, accountants, or bookkeepers, or share an account jointly so it appears natively in theirs
- [Emergency Access](Emergency-Access) -- Designate trusted contacts who can take over your account if you become incapacitated
- [Backup and Restore](Backup-and-Restore) -- Manual and automatic backups, encryption, restore, and retention policies

---

## What is Monize?

Monize is a self-hosted, web-based personal finance management application. It provides a full suite of tools for tracking your income, expenses, investments, and net worth -- all from a modern, responsive web interface.

### Key Features

- **Multi-Account Support** -- Track chequing, savings, credit cards, loans, mortgages, investments, cash, lines of credit, and assets
- **Investment Portfolio Tracking** -- Full brokerage account support with automatic price updates from Yahoo Finance
- **Recurring Transactions** -- Schedule bills, deposits, and transfers with flexible recurrence options
- **Smart Budgets** -- Auto-generated budgets from spending history with velocity tracking and proactive alerts
- **Comprehensive Reporting** -- 40+ built-in reports across 10 categories plus a custom report builder with charts
- **Multi-Currency** -- Support for 8+ currencies with automatic exchange rate updates
- **Multiple Languages** -- Display the interface in your preferred language with locale-aware date, number, and currency formatting and right-to-left layout support. See [Language](Settings-and-Security#language)
- **Tags** -- Flexible cross-category labels for transactions (e.g., "Vacation 2026", "Tax Deductible", "Reimbursable")
- **Transaction Import** -- Import CSV, OFX/QFX, and QIF files with smart column auto-matching, saved presets, automatic payee matching, and full-file multi-account QIF support
- **Email Receipts** -- Read order confirmations from a Gmail, Microsoft 365 or any IMAP mailbox and turn them into itemized transactions matched to what your bank already shows. See [Email Receipts](Email-Receipts)
- **Warranties** -- Keep each purchase's warranty with its documents and claims, add one from a transaction, get reminded before it expires, and import from Warracker. See [Warranties](Warranties)
- **Microsoft Money Full-File Import** -- Read a `.mny` file directly: accounts, transactions, transfers, splits, investments, price history, exchange rates and scheduled bills, with every balance reconciled against the file afterwards. See [Importing from Microsoft Money](Importing-from-Microsoft-Money)
- **AI Assistant** -- Ask questions about your finances in plain language and get spending insights
- **MCP Integration** -- Connect Claude Desktop or other MCP clients directly to your financial data
- **Debt Tracking** -- Debt payoff timeline projections, loan amortization schedules, and payment analysis for loans and mortgages
- **Security** -- Two-factor authentication with backup codes, "Remember Me" extended sessions, password breach checking, account lockout, refresh token rotation, rate limiting, and comprehensive security headers
- **Emergency Access** -- Designate trusted contacts who automatically receive a magic link to take over your account if you go inactive for an extended period
- **Encrypted Backups** -- Optionally wrap manual and scheduled backups in an AES-256-GCM envelope keyed by your password, safe for off-site or cloud storage
- **Self-Hosted** -- Your financial data stays on your own server
- **Progressive Web App** -- Installable on desktop and mobile for a native app-like experience with its own window, home screen icon, and cached app shell. See [Installing as a Progressive Web App](Getting-Started#installing-as-a-progressive-web-app)

### Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend  | Next.js (React), Tailwind CSS |
| Backend   | NestJS (Node.js/TypeScript) |
| Database  | PostgreSQL 16 |
| Deployment | Docker Compose, Kubernetes (Helm) |

---

## Quick Navigation

| I want to... | Go to... |
|--------------|----------|
| Set up Monize for the first time | [Getting Started](Getting-Started) |
| Import transactions from my bank | [Importing Transactions](Importing-Transactions) |
| Migrate from Quicken | [Importing from Quicken](Importing-from-Quicken) |
| Migrate from Microsoft Money | [Importing from Microsoft Money](Importing-from-Microsoft-Money) |
| Understand the dashboard | [Dashboard](Dashboard) |
| Create and manage accounts | [Accounts](Accounts) |
| Track my investments | [Investments](Investments) |
| Create a budget from my spending history | [Budgets](Budgets) |
| Set up recurring bills | [Bills and Deposits](Bills-and-Deposits) |
| Label transactions with tags | [Tags](Tags) |
| Run financial reports | [Reports](Reports) |
| View debt payoff projections | [Reports](Reports) |
| Ask AI about my finances | [AI](AI) |
| Get spending insights | [AI](AI) |
| Connect Claude Desktop to Monize | [AI](AI) |
| Back up or restore my data | [Backup and Restore](Backup-and-Restore) |
| Set up automatic backups | [Backup and Restore](Backup-and-Restore) |
| Encrypt my backups before syncing to cloud storage | [Backup and Restore](Backup-and-Restore#encrypted-backups) |
| Configure security settings | [Settings and Security](Settings-and-Security) |
| Share my accounts with a spouse, accountant, or family member | [Shared Access](Shared-Access) |
| Share a chequing account with my spouse so it shows up in their own account list | [Shared Access > Joint Accounts](Shared-Access#joint-accounts) |
| Transfer money between my account and one shared with me | [Shared Access > Transfers Between Two People's Accounts](Shared-Access#transfers-between-two-peoples-accounts) |
| Designate a trusted contact to take over my account in an emergency | [Emergency Access](Emergency-Access) |
