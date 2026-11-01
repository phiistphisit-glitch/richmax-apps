# Richmax Daily Factory Meeting V1

Build a working web app for Richmax Interprint's 15-minute daily factory management meeting.

## Goal
Create a simple, fast, iPad-first application that helps a factory manager run a daily meeting, assign follow-up actions, and close the meeting within 15 minutes.

## V1 scope
Do not add major extra features yet.

### Meeting sections
1. Today's Production Plan
2. Delayed Jobs
3. Machine Issues
4. QC / Scrap Issues
5. Material / Manpower Risks
6. Action / Escalation

### Follow-up requirements
Every issue that needs follow-up must include:
- Issue / Problem
- Owner
- Due Time
- Priority
- Status
- Result / Note

Priority values:
- Low
- Medium
- High
- Critical

Priority must be selected manually by the manager.
Do not let AI automatically assign or recommend priority.

Status values only:
- Open
- Doing
- Done
- Escalated

### Close Meeting
When Close Meeting is clicked:
- unfinished follow-up items must be prepared for Action Log
- preserve meeting date and source issue
- show a concise meeting summary

### UX
- optimized for iPad first, then mobile
- workflow should be usable within 15 minutes
- keep interaction simple and fast
- do not over-automate manager decisions

### Architecture
- keep code modular
- use local/mock data in V1
- prepare clean interfaces so Supabase can be connected in the next phase
- do not add LINE, n8n, or CEO Dashboard in V1

### Deliverables
- working V1
- run/preview instructions
- list of main files and where the Daily Meeting logic lives
- note what is still mock/local
- verify the main workflow before reporting completion
