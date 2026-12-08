# Course Information

[Repository Guide](README.md) | [English](Course-Information.md) | [한국어](Course-Information.ko.md)

> **Last Updated:** 2026-12-08

## Table of Contents

- [1. Instructor, Teaching Assistants, and Research Lab](#1-instructor-teaching-assistants-and-research-lab)
- [2. Schedule and Class Format](#2-schedule-and-class-format)
- [3. Assessment](#3-assessment)
- [4. Course Policies](#4-course-policies)
- [5. Weekly Plan and Progress](#5-weekly-plan-and-progress)
- [6. References](#6-references)

---

<br>

## 1. Instructor, Teaching Assistants, and Research Lab

- **Instructor:** Prof. Myung-Sup Kim (김명섭)
- **Research Lab:** Network Management Lab (NMLab), <http://nmlab.korea.ac.kr>. The lab works on Internet traffic monitoring and analysis and on network and system management.
- **Teaching Assistants:** 박재원 (Jaewon Park, master's student at NMLab) and 남승우 (Seungwoo Nam, master's student at NMLab). Their office is Room 306 on the third floor of Science and Technology Building 2.
- **Office Hours:** Monday periods 5-6 (13:00 ~ 15:00), in the professor's office (Room 7-305).

---

<br>

## 2. Schedule and Class Format

- **Course Description:** Students learn the basic usage of Linux systems, which are widely used in current ICT systems, their various user commands, and the applications used on Linux through theory and practice, and acquire the basic concepts.
- **Course Type:** Major Elective
- **Department:** Department of Computer Science and Software Engineering
- **Intended For:** Second- and third-year students
- **Prerequisites:** C/C++ programming (recommended)
- **Credits:** 3 (4 hours per week)
- **Class Times:** Tuesday periods 8-9 (16:00 ~ 17:50), Thursday periods 8-9 (16:00 ~ 17:50)
- **Classroom:** Room 315, Science and Technology Building 2 (7-315, Tuesday)
- **Class Format:** The course runs as a SEMO (Student Engaged MOdular) Class Type 1 (Module 2), with a 100-minute online pre-study session that includes lecture videos (50 minutes or more) on Thursday and a 100-minute main session in the classroom on Tuesday that summarizes the online content through Q&A, discussion, and practice. The lab environment is Ubuntu 24.04 (Desktop and Server) installed on VMware Workstation (Player or Pro).
- **Course Website:** Course announcements, lecture materials, lab homework, and exam results are provided through the LMS (<http://lms.korea.ac.kr>, Blackboard). Lecture materials (PDF) are uploaded at least one week in advance, and video lecture materials are shared through YouTube.

---

<br>

## 3. Assessment

| Item | Weight |
|:-----|-----:|
| Attendance | 10% |
| Lab Homework (about 10) | 30% |
| Midterm Exam | 30% |
| Final Exam | 30% |

- **Grading:** The weights may change depending on how the course proceeds, and evaluation scores are not disclosed. Missing either the midterm or the final exam results in an F. Passing the first stage of the nationally certified Linux Master Level 2 test administered by the Korea Association for ICT Promotion (KAIT, <http://www.ihd.or.kr/>) earns a bonus of 3%.
- **Assignments:** Fifteen lab homework assignments were given, from Homework 1 to Homework 15.
- **Midterm Exam:** Held in week 8, with 5-10 system programming problems. Arriving up to 10 minutes late is accepted, and later arrival counts as absence.
- **Midterm Exam Scope:** from the `00.강의소개` deck through the `ch05 파일 접근 권한 관리` deck, that is, Weeks 1-7.
- **Final Exam:** Held in week 16, with the same problem format and late-arrival rule as the midterm exam.
- **Final Exam Scope:** from the `ch06 프로세스 관리` deck through the `ch11 리눅스 유틸리티 이용하기` deck, that is, Weeks 9-15.

---

<br>

## 4. Course Policies

- **Attendance:** Attendance is checked, and each absence deducts 2% and each late arrival 0.5%. Missing one third or more of all class days results in an F. Unexcused absences are not accepted even if a certificate is submitted, so students must notify the instructor in advance, for example by email, before an absence.
- **Questions:** Urgent announcements and Q&A about the course take place in a KakaoTalk open chat room.
- **Plagiarism and Cheating:** Cheating on assignments is not allowed and carries a penalty of -100%.
- **Preparation and Participation:** Students must study the weekly lecture topics and references before class and take an active part in the discussions and Q&A in class.

---

<br>

## 5. Weekly Plan and Progress

| Week | Class Dates (Tue, Thu) | Planned Topic | Lecture Decks Covered |
|:-----|:-----|:-----|:-----|
| W01 | 3/4, 3/6 | Overview and basic usage of Unix/Linux | 00.강의소개 (Course Introduction) |
| W02 | 3/11, 3/13 | Working with directories | ch01 리눅스 설치와 기본 사용법 (Linux Installation and Basic Usage)<br>ch02 디렉터리와 파일 사용법 (1) (Using Directories and Files 1)<br>Homework 1. Linux Installation<br>Homework 2. Using Directories and Files 1 |
| W03 | 3/18, 3/20 | Working with files | ch02 디렉터리와 파일 사용법 (2) (Using Directories and Files 2)<br>(팁) 우분투 원격접속 (Tip: Remote Access to Ubuntu)<br>Homework 3. Using Directories and Files 2 |
| W04 | 3/25, 3/27 | Learning to use vi | Homework 4. Document Editing |
| W05 | 4/1, 4/3 | Using the Bash shell | ch03 문서 편집 (Document Editing)<br>ch03 실습vi (vi Lab)<br>Homework 5. vi Lab<br>Homework 6. Shell Usage |
| W06 | 4/8, 4/10 | Managing file access permissions | ch04 셸 사용법 (Shell Usage)<br>Homework 7. File Access Permission Management |
| W07 | 4/15, 4/17 | Searching for files and directories | ch05 파일 접근 권한 관리 (File Access Permission Management) |
| W08 | 4/22, 4/24 | Midterm exam | Midterm exam |
| W09 | 4/29, 5/1 | Learning process and user commands | ch06 프로세스 관리 (Process Management)<br>Homework 8. Process Management<br>Homework 9. Lab: at and crontab |
| W10 | 5/6, 5/8 | Learning file archive and compression commands | ch07 파일 시스템과 디스크 관리 (File Systems and Disk Management)<br>Homework 10. File Systems and Disk Management<br>Homework 11. Mounting HDD/USB File Systems |
| W11 | 5/13, 5/15 | Learning Internet and communication commands | ch07 디스크 관리 RAID (Disk Management: RAID)<br>Homework 12. Creating LVM and RAID 5 |
| W12 | 5/20, 5/22 | Using Unix/Linux utilities | ch10 사용자 관리 (User Management)<br>Homework 13. Lab: Setting Group Quotas |
| W13 | 5/27, 5/29 | Understanding the Unix/Linux shell | ch11 배시쉘 프로그래밍 (Bash Shell Programming)<br>실습숙제.배시쉘 프로그래밍 (Lab Homework: Bash Shell Programming)<br>Homework 14. bash shell programming |
| W14 | 6/3, 6/5 | Bash shell programming | ch08 리눅스의 부팅과 종료 (Linux Booting and Shutdown)<br>Homework 15. root Password Recovery |
| W15 | 6/10, 6/12 | Basics of system administration | ch11 리눅스 유틸리티 이용하기 (Using Linux Utilities) |
| W16 | 6/17, 6/19 | Final exam | Final exam<br>End of term |

---

<br>

## 6. References

| Type | Contents |
|:-----|:-----|
| Textbook | J. Lee, *IT CookBook, 우분투 리눅스* (Ubuntu Linux), 3rd ed. Seoul, South Korea: Hanbit Academy, 2022. |
| Reference | J. Woo, *IT CookBook, 리눅스 실습 for Beginner* (Linux Practice for Beginner). Seoul, South Korea: Hanbit Academy, 2022. |
| Lecture Slides | Lecture PPT slides (00.강의소개, ch01-ch08, ch10, ch11), lab materials, and lecture videos provided by the instructor |
| Reference Site | The official Ubuntu site (<https://ubuntu.com/>) |
| Supplementary-Unit Reference | Ubuntu 24.04 manual pages (<https://manpages.ubuntu.com/manpages/noble/>), Netplan documentation (<https://netplan.readthedocs.io/en/stable/>), systemd manual (<https://www.freedesktop.org/software/systemd/man/latest/>), RFC 959 (FTP), RFC 4251 (SSH Protocol Architecture) |
