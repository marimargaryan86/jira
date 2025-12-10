# TC Jira Test

Test repository for TeamCity Jira Cloud integration.

## Purpose

This repo is used to test the end-to-end flow of:
- TeamCity detecting Jira issue keys in commit messages
- TeamCity sending build status to Jira Cloud
- Jira Cloud displaying build information on issues

## Usage

1. Make a commit with Jira issue key in the message (e.g., `TT-1 Fix bug`)
2. Push to trigger TeamCity build
3. Check Jira issue for build status
