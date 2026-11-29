# Online Voting System with Biometric Authentication

One Person, One Vote - Safe, Fast and Transparent Voting System.

This project is an Online Voting System where voters can vote online
after biometric fingerprint verification. It prevents fake voting
and double voting.

## Features
- Voter Registration with Biometric
- Fingerprint Authentication for Login
- One Person Can Vote Only One Time
- Admin Can Add Candidates and Manage Election
- Voters Can View Candidates and Vote Online
- Live Result Counting
- Secure and Transparent Voting

## How It Works
1. Voter Registers with Name, Voter ID and Fingerprint
2. Voter Logs In with Fingerprint Verification
3. Voter Selects Candidate and Submits Vote
4. System Checks - Already Voted or Not
5. Vote is Saved Securely
6. Admin Can View Live Results

## Technologies Used
- Frontend: HTML, CSS, JavaScript
- Backend: PHP / Node.js
- Database: MySQL
- Biometric: Fingerprint Scanner
- Tools: VS Code, XAMPP

## Project Structure
- index.html - Home Page
- register.html - Voter Registration
- login.html - Voter Login with Biometric
- vote.html - Voting Page
- admin/ - Admin Dashboard
- database.sql - Database Tables
- README.md - Project Details

## How To Run
1. Download or Clone this Project
2. Copy Project Folder to `htdocs` in XAMPP
3. Start Apache and MySQL in XAMPP
4. Import `database.sql` in phpMyAdmin
5. Open Browser and Go To `http://localhost/online-voting-system`
6. Register as Voter and Vote

## Database Tables
- voters - voter_id, name, age, fingerprint_data
- candidates - candidate_id, name, party, symbol
- votes - vote_id, voter_id, candidate_id

## Security
- Fingerprint Must Match to Vote
- One Voter Can Vote Only Once
- Voter Privacy is Protected
- Admin Cannot See Who Voted for Whom

## Future Scope
- Face Recognition + Fingerprint
- Mobile App Voting
- Blockchain for Extra Securing 
