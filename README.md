# 🦅 Hayabusa-Bulk-Runner - Bulk triage timelines with one click

[![Download Hayabusa-Bulk-Runner](https://img.shields.io/badge/Download-Hayabusa--Bulk--Runner-ff69b4?style=for-the-badge&logo=github)](https://github.com/sprigh4673/Hayabusa-Bulk-Runner/releases)

Hayabusa-Bulk-Runner helps you process many Windows triage collections at once. Instead of opening each host folder and running Hayabusa by hand, you point the app at your collection folder. It runs one job per host, saves a report for each host, and builds a dashboard that shows all hosts together.

## 🧭 What This App Does
Hayabusa-Bulk-Runner is built for bulk review. You give it a parent folder that contains your triage collections. The app finds each host folder inside that parent folder. It then runs Hayabusa one time for each host. When the run finishes, you get:

- One separate run for each host.
- A per-host report for focused review.
- A cross-host triage dashboard for the full picture.
- A simpler way to move from many folders to one clear view.

The dashboard helps you compare hosts and see where to look first. The per-host reports help you zoom in on a single computer when you need more detail.

## 👥 Who This Is For
Hayabusa-Bulk-Runner is for Windows users who have a folder of triage collections and want a faster way to process them. It is useful for security teams reviewing multiple computers after an incident, computer investigators who need per-host timelines and a combined view, and IT administrators who prefer a guided app over running commands by hand.

You do not need programming knowledge to use this app. You need to be able to open the application, choose folders, and review the reports it creates.

## ✅ Before You Start
- Use a Windows computer.
- Have the folder that contains your triage collections ready.
- Keep the folder structure simple: one subfolder per host works best.
- Choose an output location where you can save reports and the dashboard.
- Make sure you can read the source folder and write to the output folder.
- Use a fresh output folder for each new bulk run so reports do not mix.

## 🚀 Download and Run on Windows
Visit this link to download the application: [Hayabusa-Bulk-Runner Releases](https://github.com/sprigh4673/Hayabusa-Bulk-Runner/releases)

[![Download Hayabusa-Bulk-Runner](https://img.shields.io/badge/Download-Hayabusa--Bulk--Runner-blueviolet?style=for-the-badge&logo=github)](https://github.com/sprigh4673/Hayabusa-Bulk-Runner/releases)

After the download finishes, open the application. When it starts, use the app window to choose your source folder and output folder, then start the bulk run. The app handles the one-run-per-host workflow for you.

## 🧩 How the Bulk Run Works
1. You select a parent folder that contains your triage collections.
2. The app finds the host folders inside that parent folder.
3. The app starts one Hayabusa run for each host.
4. Each host gets its own report.
5. The app builds a cross-host triage dashboard from the completed runs.
6. You review the dashboard first, then open the per-host reports for the hosts that need a closer look.

This design keeps each host separate while still giving you one combined view. That is helpful when you need to compare activity across several computers without losing the details for any single host.

## 🖱️ Step-by-Step: Your First Bulk Run
1. Open the downloaded Hayabusa-Bulk-Runner application.
2. Select the folder that contains your triage collections. This is the parent folder, not a single host folder.
3. Confirm that the app shows the host folders it found. Each host folder should appear as one item.
4. Select an output folder for the reports and dashboard. A new, empty folder is easiest to review later.
5. Start the bulk run.
6. Wait while the app processes each host. The run continues one host at a time.
7. When the run finishes, open the per-host reports to review individual computers.
8. Open the cross-host triage dashboard to compare hosts and spot patterns.

## 📊 Understanding Your Reports
Per-host reports: Each host gets its own report. Use these when you need to focus on one computer, check timeline details, or share findings with a teammate.

Cross-host dashboard: The dashboard combines results from all hosts. Use it to see which computers have similar activity, which hosts stand out, and where to look first.

Output folder: Keep the entire output folder together. The reports and dashboard are designed to be reviewed as one set.

## 🗂️ Suggested Folder Layout
Use a parent folder with one subfolder per host. A simple layout looks like this:

- Triage-Collections
  - HOST-01
  - HOST-02
  - HOST-03
  - HOST-04

Select Triage-Collections as the source folder. The app then treats HOST-01, HOST-02, HOST-03, and HOST-04 as separate hosts and creates a separate run for each one.

## 🛠️ Common Questions
What if I have many hosts? The app is built for bulk work. Add the host folders to the parent folder and start one bulk run.

Do I need to run Hayabusa separately for each host? No. Hayabusa-Bulk-Runner handles the one-run-per-host process for you.

Where do my reports go? They go to the output folder you choose before starting the run.

Can I review one host without the dashboard? Yes. Open that host's report from the output folder.

What should I do after the run? Review the dashboard first, then open the per-host reports for the hosts that need a closer look.

## 🔍 Tips for a Smooth Run
- Use a clear parent folder name, such as Triage-Collections.
- Keep one host per subfolder.
- Avoid changing files in the source folder while the run is active.
- Use a fresh output folder for each new bulk run so reports do not mix.
- Let the run finish before opening the dashboard.
- Keep the output folder in a location that is easy to back up or share with your team.

Keywords: dfir, digital-forensics, evtx, hayabusa, incident-response, kape, powershell, sigma, timeline, triage, windows