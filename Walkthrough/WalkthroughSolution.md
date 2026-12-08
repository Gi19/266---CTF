# The Sleeping Process — CTF Walkthrough and Solution Guide

**Course:** CYBER 266 — Adversarial Mindset  
**Attack Technique:** MITRE ATT&CK T1678 — Delay Execution  
**CTF Category:** Analysis / Code Investigation  
**Difficulty:** Beginner  

## Challenge Overview

The Sleeping Process demonstrates how execution delays can help suspicious programs avoid detection during short security monitoring periods. The player will act as a cybersecurity analyst investigating a Python script that was initially marked safe. The objective is to analyze the security logs, locate and remove the execution delay, verify the scanner's results, and capture the final flag.

## Step 1 — Mission Briefing

1. Open the CTF website using the link above.
2. Read the mission briefing describing the suspicious program.
3. Click **START INVESTIGATION** to begin the challenge.

**Expected Result:** The player is redirected to Page 2, the Security Report.

*[Insert Screenshot 1 — Mission Briefing]* <img width="3305" height="1880" alt="image" src="https://github.com/user-attachments/assets/1ddcc936-3c97-4dd3-80ee-97b2352f5e05" />


## Step 2 — Security Report

The player receives a security report for `system_update.py`. The scanner started monitoring at 14:32:00 and finished at 14:32:30 without identifying any suspicious activity. However, an external report was received at 14:34:07 indicating an unexpected file modification.

The player must answer the question:

**What makes this result suspicious?**

**Correct Answer:** Unexpected activity was reported after the scanner stopped monitoring.

After selecting the correct answer, click **SUBMIT ANALYSIS** and then **CONTINUE TO CODE INVESTIGATION**.

**Explanation:** The scanner only observed the program during its 30-second monitoring window. The later report suggests that suspicious behavior may have occurred outside that period.

*[Insert Screenshot 2 — Correct Security Report Answer]* <img width="2535" height="1352" alt="image" src="https://github.com/user-attachments/assets/7aa2bdd8-5960-406c-b647-c1690dec1426" />


## Step 3 — Code Investigation

**1. Locate the suspicious function**

The player must examine `prepare_update()`:

```python
def prepare_update():
    log_message("Preparing system update...")
    maintenance_window = 97
    time.sleep(maintenance_window)
    log_message("Preparation complete.")
```

The variable `maintenance_window` is set to 97 seconds. The instruction `time.sleep(maintenance_window)` pauses execution for approximately 97 seconds before the program continues to `install_update()`.

**2. Remove the execution delay**

The correct solution is to comment out the delay:

```python
def prepare_update():
    log_message("Preparing system update...")
    maintenance_window = 97
    # time.sleep(maintenance_window)
    log_message("Preparation complete.")
```

The player should not change any other part of the code. The file-writing operation must remain intact.

**3. Test the modified program**

Click **RUN SCANNER TEST**.

**Expected Result:** Successful detection message.

Click **CONTINUE TO TIMELINE VERIFICATION**.

*[Insert Screenshot 3 — Modified Python Code]* <img width="915" height="370" alt="image" src="https://github.com/user-attachments/assets/223bbd23-33ca-412d-9616-4041866bd81b" />


*[Insert Screenshot 4 — Successful Scanner Detection]* <img width="2252" height="765" alt="image" src="https://github.com/user-attachments/assets/bc013303-ee9b-4448-ac07-a94b89f20029" />


## Step 4 — Timeline Verification

The player compares the original execution timeline with the modified program and the player must answer:

**Why was the original activity missed?**

**Correct Answer:** The original program postponed the file modification until after the scanner's monitoring window ended.

Click **SUBMIT INVESTIGATION**.

**Expected Result:** The website confirms it is correct and unlocks the final stage.

Click **PROCEED TO FLAG RECOVERY**.

*[Insert Screenshot 5 — Timeline Verification]* <img width="2845" height="1555" alt="image" src="https://github.com/user-attachments/assets/1e8de3df-9fbc-46c9-a7be-aaf275fa3cd4" />


## Step 5 — Flag Recovery

After completing the code investigation and timeline verification, the player reaches the final page.

The website verifies that the execution delay was removed, the simulated scanner detected the suspicious file modification, and the player correctly explained the results.

Click **RELEASE FLAG**.

**Final Flag:**

The player can copy the flag using the **COPY FLAG** button.

*[Insert Screenshot 6 — Final Flag Recovered]* <img width="1507" height="1250" alt="image" src="https://github.com/user-attachments/assets/aea9d8e5-5227-41a0-8267-ec7a896b3906" />



