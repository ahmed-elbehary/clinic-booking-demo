# Clinic Booking Demo

An Arabic-first, mobile-first booking page for clinics and medical centers. A patient picks a branch, a service, a doctor, a day and a time slot, then sends the booking. The whole flow takes about a minute on a phone.

**Live demo:** https://ahmed-elbehary.pages.dev/medical/

> This is a demo for a fictional clinic («عيادة مِسك للأسنان»). All names, doctors, branches and time slots are sample data. No patient data is collected or stored.

![Desktop view](docs/desktop.jpg)

## What it shows

- **Multi-branch booking** on one page: branch → service (with duration) → doctor → day → time slot.
- **Availability at a glance**: each doctor card shows their earliest free slot, taken slots are disabled, and the clinic's day off (Friday) is skipped. A slot can't be double-booked.
- **Booking confirmation** with a reference code (e.g. `MS-1234`).
- **Reception view**: the desk sees every booking sorted by time and marks it as booked, arrived, no-show or cancelled.
- **Right-to-left Arabic UI** built for phones first, then scaled up to desktop.
- **No diagnoses and no medical records**: the page only handles appointment details. In this demo, bookings are saved only in the visitor's own browser (`localStorage`).

<img src="docs/mobile.jpg" alt="Mobile view" width="320" />

## Tech

- Plain HTML, CSS and vanilla JavaScript in a single file, with no framework and no build step.
- Hosted on Cloudflare Pages.

## Run it locally

Open `index.html` in a browser. That's it.

## Built by

**Ahmed Elbehary**: AI Video · Web Apps · Automation
Portfolio: https://ahmed-elbehary.pages.dev · LinkedIn: https://www.linkedin.com/in/ahmed-elbehary/

Want this page under your clinic's name, with your branches, doctors and hours? Reach out through the portfolio.
