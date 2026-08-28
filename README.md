# \# ?? Hidden Data Challenge #001

# 

# \## Investigation Brief

# 

# A file named `evidence.txt` has been provided for analysis.

# 

# At first glance, the file appears completely normal.

# 

# However, there is additional information associated with this file that may not be visible through ordinary file viewing.

# 

# \## Your Mission

# 

# Investigate the file and determine:

# 

# 1\. What is hidden?

# 2\. Where is the hidden information stored?

# 3\. What technology or filesystem feature is involved?

# 4\. How did you discover it?

# 5\. What evidence supports your findings?

# 

# \## ?? Important: Challenge File

# 

# This challenge involves an \*\*NTFS Alternate Data Stream (ADS)\*\*.

# 

# The original challenge file must be investigated on a Windows system using NTFS.

# 

# \*\*Do not simply download `evidence.txt` from the GitHub file viewer.\*\*

# 

# Git/GitHub does not preserve NTFS Alternate Data Streams. A file downloaded directly from GitHub may therefore contain only the normal visible contents and not the hidden challenge data.

# 

# The actual challenge artifact should be obtained from the challenge download provided by the organizer.

# 

# \## Rules

# 

# \- Do not modify or delete the original challenge file.

# \- Document your investigation process.

# \- Provide screenshots or other evidence supporting your findings.

# \- Do not simply guess the answer.

# \- Do not reveal the hidden information to other participants.

# 

# \## Suggested Investigation

# 

# You may use Windows PowerShell and appropriate forensic tools to investigate the file.

# 

# For example:

# 

# ```powershell

# Get-Item .\\evidence.txt -Stream \*

