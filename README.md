# IEEE Anurag University Student Branch Website

The website we built for the IEEE Student Branch at Anurag University, Hyderabad. It gives the branch and each of its chapters a page of their own.

**When:** built during the 2023-24 branch term, code published to GitHub in March 2025

## Why we built it

The student branch runs several chapters and needed one official place to point people to. We kept the site simple: mostly static content, rendered on the server, with no frontend framework.

It got more than 3,000 visits in the three days after it went live.

## What's on it

| Page | Route |
| --- | --- |
| Student Branch home | `/` |
| Computer Society | `/chapters/CS` |
| Circuits and Systems | `/chapters/CAS` |
| Computational Intelligence | `/chapters/CIS` |
| Geoscience and Remote Sensing | `/chapters/GRSS` |
| Power & Energy | `/chapters/PES` |
| Intelligent Transportation Systems | `/chapters/ITS` |
| Robotics and Automation / Nanotechnology | `/chapters/RA-NANO` |

The members, events and contact routes exist, but they only show a "Work Under Progress" page.

## Built with

Node.js, Express, EJS templates, Bootstrap, Owl Carousel, and WOW.js with Animate.css for the scroll animations. We hosted it on Cyclic's free tier.

## Running it locally

You'll need Node.js and npm.

```bash
git clone https://github.com/vbobbadi/IEEE-Anurag-University-Student-Branch-Website.git
cd IEEE-Anurag-University-Student-Branch-Website
npm install
npm start
```

Then open http://localhost:3000.

The photos aren't in this repo, for privacy reasons, so you'll see missing images. To add your own, put them in `public/images`.

## Where things are

```
app.js                    Express setup
bin/www                   starts the server
app_server/routes/        URL routes
app_server/controllers/   picks the page for each route
app_server/views/         EJS pages, one per chapter
public/                   CSS, JavaScript and libraries
```

## Team

- Karthik Rao Padala ([@KARTHIK-RAO-4572](https://github.com/KARTHIK-RAO-4572)), branch webmaster 2023-24
- Venu Gopal Bobbadi ([@vbobbadi](https://github.com/vbobbadi))

This is a copy of the team project. The original is at [KARTHIK-RAO-4572/IEEE-Anurag-University-Student-Branch-Website](https://github.com/KARTHIK-RAO-4572/IEEE-Anurag-University-Student-Branch-Website).
