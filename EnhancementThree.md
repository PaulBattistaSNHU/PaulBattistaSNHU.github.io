---
layout: default
title: Enhancement Three
---

[Return]({{ '/' | relative_url }}) | 
[Enhancement Two]({{ '/EnhancementOne.html' | relative_url }}) |
[Enhancement Three]({{ '/EnhancementTwo.html' | relative_url }})

# Enhancement Three Databases
## Enhancement Narrative
  The artifact that I chose for my third enhancement was an Android weight-tracking application that I originally developed for CS 360: Mobile Architecture and Programming at SNHU. The original application used a relatively simple SQLite database to store usernames, passwords, goal weights, and weight measurements entered by users. I selected this artifact because I noticed several areas where the database's structure, security, and data integrity could be improved. I felt that addressing these weaknesses would provide an opportunity to demonstrate my understanding of database design and security while improving the application's overall reliability.

  One of the most significant changes I made was improving how user passwords are stored and verified. The original database stored passwords in plaintext, which presented an obvious security concern if someone gained access to the database. To address this, I implemented password hashing using PBKDF2WithHmacSHA256 with 600,000 iterations and a randomly generated 16-byte salt for each password. The application stores the iteration count, salt, and resulting hash rather than the original password, allowing passwords to be verified without storing them in plaintext. I also removed the original plaintext password column from the database entirely.

  Additionally, I strengthened the relationships between database tables by enabling foreign key enforcement and requiring weight records to reference an existing user. Weight measurements must be greater than zero, and updates or deletions must match both the weight record's ID and the user's ID. I also implemented additional input validation to reject invalid measurements before they are stored. These changes help prevent invalid records and restrict users from modifying weight entries belonging to another account.

  Another important part of this enhancement was improving how database upgrades were handled. The original application used a destructive upgrade process that deleted and recreated database tables whenever the version changed, resulting in the loss of existing records. I replaced this approach with versioned migrations designed to preserve existing data while updating the database structure. The final migration to database version 5 rebuilt the user table without the plaintext password column while retaining existing user IDs, password hashes, goal weights, and associated weight records. I also implemented tests to verify that migrations preserved valid data and rejected upgrades when required password hashes were missing.

  To verify these improvements, I implemented 14 automated tests across three test classes, all of which passed. Five tests covered password hashing and verification, five examined database security and record ownership, and four evaluated database migration behavior. These included checking that incorrect passwords were rejected, users could not modify another user's records, invalid measurements were prevented, and existing data was preserved during supported migrations. I also manually tested the application to confirm that the existing functionality continued working after the database changes.

  I believe this enhancement demonstrates the most progress toward Course Outcome 5 by identifying vulnerabilities and implementing measures to protect user information and maintain database integrity. Outcome 4 is also demonstrated through the application of established database techniques and development tools, while Outcome 3 is supported by evaluating migration approaches and using automated tests to verify their behavior. I believe Outcome 2 is demonstrated through documenting my technical decisions and explaining the changes in this narrative and my ePortfolio. 

  One of the biggest challenges I encountered was unexpectedly losing my application's stored weight records while running automated tests. Initially, I suspected a problem with my migration code and spent considerable time investigating how the database was being upgraded. After further testing, I found that records were preserved during normal application use and redeployment but disappeared after running instrumented tests on the same emulator. This experience showed me the importance of separating development and testing environments. I eventually began using a dedicated emulator for automated testing to avoid putting my existing application data at risk.

  This experience also reinforced the importance of maintaining backups before performing database upgrades or other significant changes. Although the migrations themselves were tested successfully, I learned that verifying code is only one part of protecting data throughout development. Overall, this enhancement helped me develop a better understanding of database security, data integrity, and the importance of planning for unexpected problems when modifying existing software.

## Relevant Source Code
### Database and Security
- [DataBase.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/DataBase.java) — Manages the SQLite database, enforces record ownership, implements database constraints, and handles versioned migrations.
- [PasswordHasher.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/main/java/com/snhu/projecttwopaulbattista/PasswordHasher.java) — Implements PBKDF2WithHmacSHA256 password hashing, random salts, and password verification.

### Automated Testing
- [PasswordHasherTest.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/androidTest/java/com/snhu/projecttwopaulbattista/PasswordHasherTest.java) — Tests password hashing and verification.
- [DatabaseSecurityTest.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/androidTest/java/com/snhu/projecttwopaulbattista/DatabaseSecurityTest.java) — Tests database constraints and user-specific record access.
- [DatabaseMigrationTest.java](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/blob/main/WeightTracker_Final/app/src/androidTest/java/com/snhu/projecttwopaulbattista/DatabaseMigrationTest.java) — Verifies database upgrades and preservation of existing records.

---
[View Enhanced Android Application](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/tree/main/WeightTracker_Final) |
[View Original Artifact](https://github.com/PaulBattistaSNHU/WeightTrackerApp-CS499Capstone/tree/main/UnenhancedArtifact)

---
[Return]({{ '/' | relative_url }}) | 
[Enhancement Two]({{ '/EnhancementOne.html' | relative_url }}) |
[Enhancement Three]({{ '/EnhancementTwo.html' | relative_url }})
