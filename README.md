<h1 align="center">Moqra'a · مقرأة تجارة لن تبور</h1>
<p align="center"><b>Quran memorization app for women: study circles, live sessions and teacher follow-up · Saudi Arabia</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/BLoC%20%2F%20Cubit-0175C2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/Jitsi-1D76BA?style=for-the-badge&logo=jitsi&logoColor=white" />
</p>

<p align="center">
  <a href="https://apps.apple.com/eg/app/%D9%85%D9%82%D8%B1%D8%A3%D8%A9-%D8%AA%D8%AC%D8%A7%D8%B1%D8%A9-%D9%84%D9%86-%D8%AA%D8%A8%D9%88%D8%B1/id6770647661"><b>📲 Download on the App Store</b></a>
</p>

> 🔒 **Showcase only.** This is a client project, so the source code is private. This page describes what I built.

## About

Moqra'a manages online Quran circles (Halaqat) for women. Students pick a section that fits their level, request to join a circle, attend live sessions and submit recitation recordings. Teachers run the circles, review recordings, take attendance and follow each student's progress.

**My role:** I built the Flutter app end to end (April 2025) and published it to the App Store.

## Screenshots

### Student

<p align="center">
  <img src="screenshots/01-onboarding.jpg" width="200" alt="Onboarding" />
  <img src="screenshots/02-student-home.jpg" width="200" alt="Student home" />
  <img src="screenshots/03-section-circles.jpg" width="200" alt="Circles in a section" />
  <img src="screenshots/04-waiting-hall.jpg" width="200" alt="Waiting hall: join requests" />
</p>
<p align="center">
  <img src="screenshots/05-recordings.jpg" width="200" alt="Recitation recordings" />
  <img src="screenshots/06-live-session.jpg" width="200" alt="Joining a live session" />
</p>

### Teacher

<p align="center">
  <img src="screenshots/07-teacher-circles.jpg" width="200" alt="Teacher circles" />
  <img src="screenshots/08-attendance.jpg" width="200" alt="Attendance log" />
</p>

## Features

- **Two roles in one app:** separate flows for students and teachers
- **Sections and circles:** browse sections by level, see each circle's teacher, schedule, requirements and available seats
- **Join requests and waiting hall:** request to join, see your place in the queue, cancel a request, get notified when accepted
- **Live sessions:** start or join video circles from inside the app (Jitsi Meet), with session recording
- **Recitation recordings:** record or upload audio, and track whether the teacher has reviewed it
- **Attendance:** present, late and absent records with minutes attended
- **Warnings system:** automatic first warning, second warning and dismissal after repeated absence
- **Certificates:** teachers issue certificates with grades; students view them
- **Reports:** circle and section reports with attendance rates per student
- **Push notifications** with deep links to the right screen (Firebase FCM)
- **Authentication:** login, sign-up, email verification and password reset (JWT)
- **Arabic and English** with full RTL support, plus onboarding screens
- Polished UX: skeleton loading, empty states and clear Arabic error messages

## Tech stack

| Area | Tools |
|---|---|
| Framework | Flutter, Dart |
| State management | flutter_bloc (Cubit) |
| Networking | Dio, REST API |
| Audio | record, just_audio, audioplayers |
| Video | Jitsi Meet SDK |
| Notifications | Firebase Cloud Messaging |
| Localization | flutter_localizations (Arabic / English) |

---

<p align="center">Built by <a href="https://github.com/senosigomaa">Senosi Gomaa</a> · <a href="https://senosigomaa.site/">Portfolio</a></p>
