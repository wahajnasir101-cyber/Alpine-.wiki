
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#061b1b">
<title>Alpine Ascents | Explore Beyond</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
/* =========================================================
   ALPINE ASCENTS — PREMIUM EXPEDITION WEBSITE
   Single-file HTML / CSS / JavaScript
========================================================= */

:root{
  --bg:#061716;
  --bg2:#092321;
  --bg3:#0d302e;
  --teal:#32e0c7;
  --teal2:#0aa99b;
  --white:#f2fbf9;
  --muted:#a0bbb6;
  --line:rgba(150,230,218,.15);
  --gold:#d7bd83;
  --container:1240px;
}

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
  scroll-padding-top:90px;
}

body{
  background:var(--bg);
  color:var(--white);
  font-family:"DM Sans",sans-serif;
  overflow-x:hidden;
}

body.menu-open{
  overflow:hidden;
}

img{
  display:block;
  max-width:100%;
}

a{
  color:inherit;
  text-decoration:none;
}

button,input,select,textarea{
  font:inherit;
}

button{
  cursor:pointer;
}

::selection{
  background:var(--teal);
  color:#041615;
}

.container{
  width:min(var(--container),90%);
  margin:auto;
}

.section{
  padding:110px 0;
  position:relative;
}

.section-dark{
  background:#081e1d;
}

.section-deep{
  background:#041211;
}

.section-label{
  color:var(--teal);
  font-size:11px;
  font-weight:700;
  letter-spacing:3px;
  text-transform:uppercase;
  display:flex;
  align-items:center;
  gap:12px;
  margin-bottom:18px;
}

.section-label:before{
  content:"";
  width:32px;
  height:1px;
  background:var(--teal);
}

.section-heading{
  font-family:Manrope,sans-serif;
  font-size:clamp(36px,5vw,64px);
  font-weight:800;
  letter-spacing:-2.5px;
  line-height:1.08;
}

.section-heading span{
  color:var(--teal);
}

.section-description{
  color:var(--muted);
  font-size:14px;
  line-height:1.9;
  max-width:510px;
}

.section-header{
  display:flex;
  justify-content:space-between;
  align-items:end;
  gap:35px;
  margin-bottom:48px;
}

.section-header .section-description{
  max-width:420px;
}

.btn{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:12px;
  min-height:49px;
  padding:0 23px;
  border:1px solid transparent;
  border-radius:3px;
  font-size:12px;
  font-weight:700;
  letter-spacing:.5px;
  transition:.3s ease;
}

.btn-primary{
  background:var(--teal);
  color:#05201d;
}

.btn-primary:hover{
  background:#a4fff1;
  transform:translateY(-3px);
  box-shadow:0 12px 35px rgba(50,224,199,.15);
}

.btn-outline{
  border-color:rgba(255,255,255,.4);
  color:white;
}

.btn-outline:hover{
  border-color:var(--teal);
  color:var(--teal);
  transform:translateY(-2px);
}

.btn-dark{
  background:#0d302e;
  color:var(--teal);
  border:1px solid rgba(50,224,199,.2);
}

.btn-dark:hover{
  background:#154541;
}

/* =========================================================
   HEADER
========================================================= */

.header{
  position:fixed;
  inset:0 0 auto;
  z-index:1000;
  padding:22px 0;
  transition:.35s ease;
}

.header.scrolled{
  background:rgba(4,19,18,.92);
  backdrop-filter:blur(20px);
  border-bottom:1px solid var(--line);
  padding:13px 0;
}

.nav{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:25px;
}

.brand{
  font-family:Manrope,sans-serif;
  font-size:20px;
  font-weight:800;
  letter-spacing:1px;
  line-height:1;
  flex-shrink:0;
}

.brand .brand-accent{
  color:var(--teal);
}

.brand small{
  display:block;
  margin-top:8px;
  font-size:8px;
  font-weight:600;
  letter-spacing:4px;
  color:#a6c6c0;
}

.nav-links{
  display:flex;
  align-items:center;
  gap:28px;
}

.nav-links>a{
  color:#d6e8e4;
  font-size:12px;
  transition:.25s;
}

.nav-links>a:hover{
  color:var(--teal);
}

.nav-links .nav-book{
  border:1px solid var(--teal);
  color:var(--teal);
  padding:12px 17px;
}

.nav-links .nav-book:hover{
  background:var(--teal);
  color:#05201d;
}

.menu-toggle{
  display:none;
  width:43px;
  height:43px;
  background:transparent;
  border:1px solid var(--line);
  color:white;
  font-size:24px;
}

/* =========================================================
   HERO + IMAGE SLIDESHOW
========================================================= */

.hero{
  min-height:790px;
  height:100svh;
  max-height:1100px;
  position:relative;
  display:flex;
  align-items:center;
  overflow:hidden;
  background:#061716;
}

.hero-slideshow{
  position:absolute;
  inset:0;
  z-index:0;
}

.hero-slide{
  position:absolute;
  inset:0;
  background-size:cover;
  background-position:center;
  opacity:0;
  transform:scale(1.04);
  transition:opacity 1.8s ease,transform 8s ease;
}

.hero-slide.active{
  opacity:1;
  transform:scale(1);
}

.hero-slide:nth-child(1){
  background-image:url("https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=2200&q=90");
}

.hero-slide:nth-child(2){
  background-image:url("https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=2200&q=90");
}

.hero-slide:nth-child(3){
  background-image:url("https://images.unsplash.com/photo-1464278533981-50106e6176b1?auto=format&fit=crop&w=2200&q=90");
}

.hero-slide:nth-child(4){
  background-image:url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=2200&q=90");
}

.hero-overlay{
  position:absolute;
  inset:0;
  z-index:1;
  background:
    linear-gradient(90deg,rgba(3,17,16,.94) 0%,rgba(3,17,16,.76) 36%,rgba(3,17,16,.28) 75%,rgba(3,17,16,.18) 100%),
    linear-gradient(0deg,#061716 0%,rgba(6,23,22,.25) 30%,rgba(6,23,22,.12) 70%,rgba(6,23,22,.55) 100%);
}

.hero-content{
  position:relative;
  z-index:2;
  padding-top:75px;
  max-width:820px;
}

.hero-kicker{
  color:var(--teal);
  font-size:11px;
  font-weight:700;
  letter-spacing:4px;
  text-transform:uppercase;
  display:flex;
  align-items:center;
  gap:13px;
  margin-bottom:28px;
}

.hero-kicker:before{
  content:"";
  width:45px;
  height:1px;
  background:var(--teal);
}

.hero h1{
  font-family:Manrope,sans-serif;
  font-size:clamp(58px,9vw,112px);
  line-height:.94;
  letter-spacing:-6px;
  font-weight:800;
}

.hero h1 .outline{
  color:transparent;
  -webkit-text-stroke:1px #e4f6f2;
}

.hero-text{
  color:#c6d9d4;
  max-width:540px;
  font-size:15px;
  line-height:1.9;
  margin:30px 0 35px;
}

.hero-actions{
  display:flex;
  gap:14px;
  flex-wrap:wrap;
}

.hero-bottom{
  position:absolute;
  z-index:3;
  bottom:35px;
  left:5%;
  right:5%;
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.hero-note{
  color:#c1d6d1;
  font-size:10px;
  letter-spacing:2px;
}

.slide-controls{
  display:flex;
  align-items:center;
  gap:12px;
}

.slide-number{
  font-size:11px;
  color:var(--teal);
  letter-spacing:2px;
}

.slide-dots{
  display:flex;
  gap:7px;
}

.slide-dot{
  width:22px;
  height:3px;
  border:0;
  background:rgba(255,255,255,.35);
  transition:.3s;
}

.slide-dot.active{
  width:38px;
  background:var(--teal);
}

.slide-arrow{
  width:36px;
  height:36px;
  background:rgba(5,24,22,.6);
  border:1px solid rgba(255,255,255,.25);
  color:white;
  transition:.3s;
}

.slide-arrow:hover{
  background:var(--teal);
  color:#061716;
}

.hero-side-label{
  position:absolute;
  z-index:3;
  right:5%;
  top:50%;
  writing-mode:vertical-rl;
  color:rgba(255,255,255,.65);
  font-size:9px;
  letter-spacing:4px;
  transform:translateY(-50%);
}

/* =========================================================
   TRUST STRIP
========================================================= */

.trust-strip{
  background:#092321;
  border-top:1px solid var(--line);
  border-bottom:1px solid var(--line);
  padding:25px 0;
}

.trust-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:25px;
}

.trust-item{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:14px;
}

.trust-symbol{
  font-size:23px;
  color:var(--teal);
}

.trust-item strong{
  display:block;
  font-size:12px;
}

.trust-item small{
  color:var(--muted);
  font-size:10px;
  display:block;
  margin-top:5px;
}

/* =========================================================
   EXPEDITION CARDS
========================================================= */

.expedition-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:22px;
}

.expedition-card{
  background:#0a2523;
  border:1px solid var(--line);
  overflow:hidden;
  transition:.4s ease;
}

.expedition-card:hover{
  transform:translateY(-8px);
  border-color:rgba(50,224,199,.55);
}

.expedition-image{
  height:285px;
  position:relative;
  overflow:hidden;
}

.expedition-image img{
  width:100%;
  height:100%;
  object-fit:cover;
  transition:transform .8s ease;
}

.expedition-card:hover .expedition-image img{
  transform:scale(1.08);
}

.expedition-image:after{
  content:"";
  position:absolute;
  inset:0;
  background:linear-gradient(0deg,#0a2523,transparent 65%);
}

.expedition-tag{
  position:absolute;
  top:20px;
  left:20px;
  z-index:2;
  padding:8px 11px;
  background:rgba(4,23,21,.85);
  color:var(--teal);
  font-size:9px;
  font-weight:700;
  letter-spacing:2px;
}

.expedition-body{
  padding:25px;
}

.expedition-body h3{
  font-family:Manrope,sans-serif;
  font-size:24px;
  margin-bottom:12px;
}

.expedition-body p{
  color:var(--muted);
  font-size:13px;
  line-height:1.8;
  min-height:70px;
}

.expedition-meta{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:10px;
  border-top:1px solid var(--line);
  padding-top:18px;
  margin-top:22px;
  font-size:10px;
  letter-spacing:1px;
  color:#c4d8d3;
}

.expedition-meta a{
  color:var(--teal);
  font-weight:700;
}

.card-link{
  display:inline-flex;
  align-items:center;
  gap:8px;
  color:var(--teal);
  font-size:11px;
  font-weight:700;
  letter-spacing:1px;
  margin-top:20px;
}

.card-link:hover{
  gap:13px;
}

/* =========================================================
   FEATURED DESTINATION
========================================================= */

.feature-layout{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:75px;
  align-items:center;
}

.feature-photo{
  position:relative;
  min-height:570px;
}

.feature-photo img{
  width:100%;
  height:570px;
  object-fit:cover;
}

.feature-photo:before{
  content:"";
  position:absolute;
  width:130px;
  height:130px;
  top:-15px;
  left:-15px;
  border-top:1px solid var(--teal);
  border-left:1px solid var(--teal);
  z-index:2;
}

.feature-photo:after{
  content:"";
  position:absolute;
  bottom:-15px;
  right:-15px;
  width:130px;
  height:130px;
  border-bottom:1px solid var(--teal);
  border-right:1px solid var(--teal);
}

.feature-badge{
  position:absolute;
  bottom:30px;
  right:-25px;
  z-index:3;
  background:var(--teal);
  color:#05201d;
  padding:23px 28px;
  font-family:Manrope,sans-serif;
  font-weight:800;
  font-size:24px;
}

.feature-badge small{
  display:block;
  font-size:9px;
  letter-spacing:2px;
  margin-top:7px;
}

.feature-copy .section-description{
  margin:25px 0;
}

.feature-facts{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:20px;
  margin:30px 0;
}

.feature-fact{
  border-left:2px solid var(--teal);
  padding-left:15px;
}

.feature-fact strong{
  font-family:Manrope,sans-serif;
  display:block;
  font-size:22px;
}

.feature-fact small{
  color:var(--muted);
  font-size:11px;
}

/* =========================================================
   EXPERIENCE TYPES
========================================================= */

.experience-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:18px;
}

.experience-card{
  padding:30px 25px;
  background:linear-gradient(145deg,#0d302e,#081d1c);
  border:1px solid var(--line);
  transition:.35s;
}

.experience-card:hover{
  border-color:var(--teal);
  transform:translateY(-5px);
}

.experience-icon{
  font-size:27px;
  color:var(--teal);
  margin-bottom:25px;
}

.experience-card h3{
  font-family:Manrope,sans-serif;
  font-size:17px;
  margin-bottom:12px;
}

.experience-card p{
  color:var(--muted);
  font-size:12px;
  line-height:1.8;
}

/* =========================================================
   MOUNTAIN JOURNAL
========================================================= */

.journal-grid{
  display:grid;
  grid-template-columns:1.25fr 1fr 1fr;
  gap:20px;
}

.journal-card{
  min-height:380px;
  display:flex;
  flex-direction:column;
  justify-content:end;
  padding:28px;
  position:relative;
  overflow:hidden;
  background:#0a2422;
}

.journal-card img{
  position:absolute;
  inset:0;
  width:100%;
  height:100%;
  object-fit:cover;
  transition:transform .8s;
}

.journal-card:hover img{
  transform:scale(1.07);
}

.journal-card:after{
  content:"";
  position:absolute;
  inset:0;
  background:linear-gradient(0deg,rgba(3,17,16,.96),rgba(3,17,16,.05) 85%);
}

.journal-content{
  position:relative;
  z-index:2;
}

.journal-category{
  color:var(--teal);
  font-size:10px;
  letter-spacing:2px;
  margin-bottom:15px;
}

.journal-card h3{
  font-family:Manrope,sans-serif;
  font-size:24px;
  line-height:1.25;
  margin-bottom:13px;
}

.journal-card p{
  color:#bdd2cd;
  font-size:12px;
  line-height:1.8;
}

/* =========================================================
   SAFETY AND RESPONSIBILITY
========================================================= */

.safety-grid{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:18px;
}

.safety-card{
  background:#0a2422;
  border:1px solid var(--line);
  padding:28px;
}

.safety-number{
  color:var(--teal);
  font-size:11px;
  letter-spacing:2px;
  margin-bottom:22px;
}

.safety-card h3{
  font-family:Manrope,sans-serif;
  font-size:17px;
  margin-bottom:13px;
}

.safety-card p{
  color:var(--muted);
  font-size:12px;
  line-height:1.8;
}

/* =========================================================
   GALLERY
========================================================= */

.gallery-grid{
  display:grid;
  grid-template-columns:1.3fr 1fr 1fr;
  grid-template-rows:220px 220px;
  gap:15px;
}

.gallery-item{
  position:relative;
  overflow:hidden;
  cursor:pointer;
}

.gallery-item:first-child{
  grid-row:span 2;
}

.gallery-item img{
  width:100%;
  height:100%;
  object-fit:cover;
  transition:transform .7s;
}

.gallery-item:hover img{
  transform:scale(1.08);
}

.gallery-item:after{
  content:"";
  position:absolute;
  inset:0;
  background:linear-gradient(0deg,rgba(4,20,19,.55),transparent 60%);
  opacity:.7;
  transition:.3s;
}

.gallery-item:hover:after{
  opacity:1;
}

.gallery-caption{
  position:absolute;
  z-index:2;
  bottom:18px;
  left:20px;
  color:white;
  font-size:11px;
  letter-spacing:1px;
}

/* =========================================================
   TESTIMONIALS
========================================================= */

.testimonial-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.testimonial{
  background:#0a2422;
  border:1px solid var(--line);
  padding:30px;
}

.stars{
  color:var(--gold);
  letter-spacing:4px;
  font-size:12px;
  margin-bottom:22px;
}

.testimonial blockquote{
  color:#d7e8e3;
  font-size:14px;
  line-height:1.9;
}

.testimonial-person{
  border-top:1px solid var(--line);
  margin-top:25px;
  padding-top:20px;
  display:flex;
  align-items:center;
  gap:14px;
}

.person-avatar{
  width:42px;
  height:42px;
  border-radius:50%;
  background:#174541;
  display:grid;
  place-items:center;
  color:var(--teal);
  font-weight:700;
}

.testimonial-person strong{
  display:block;
  font-size:12px;
}

.testimonial-person small{
  display:block;
  color:var(--muted);
  font-size:10px;
  margin-top:5px;
}

/* =========================================================
   FAQ
========================================================= */

.faq-layout{
  display:grid;
  grid-template-columns:.8fr 1.2fr;
  gap:70px;
}

.faq-list{
  border-top:1px solid var(--line);
}

.faq-item{
  border-bottom:1px solid var(--line);
}

.faq-question{
  width:100%;
  background:none;
  border:0;
  color:white;
  padding:22px 0;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:20px;
  text-align:left;
  font-size:14px;
  font-weight:600;
}

.faq-question span:last-child{
  color:var(--teal);
  font-size:20px;
  transition:.3s;
}

.faq-item.open .faq-question span:last-child{
  transform:rotate(45deg);
}

.faq-answer{
  max-height:0;
  overflow:hidden;
  transition:max-height .35s ease;
}

.faq-answer p{
  color:var(--muted);
  font-size:13px;
  line-height:1.9;
  padding:0 0 22px;
}

/* =========================================================
   BOOKING / CONTACT
========================================================= */

.booking-section{
  background:
    linear-gradient(100deg,rgba(4,18,17,.95),rgba(5,31,29,.93)),
    url("https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1800&q=85") center/cover;
}

.booking-layout{
  display:grid;
  grid-template-columns:.85fr 1.15fr;
  gap:65px;
  align-items:start;
}

.booking-copy p{
  color:var(--muted);
  line-height:1.9;
  font-size:14px;
  margin:25px 0;
}

.booking-contact{
  border-top:1px solid var(--line);
  padding-top:25px;
  margin-top:30px;
}

.booking-contact small{
  display:block;
  color:var(--teal);
  font-size:10px;
  letter-spacing:2px;
  margin-bottom:10px;
}

.booking-contact strong{
  font-size:14px;
}

.booking-form{
  background:#0b2523;
  border:1px solid var(--line);
  padding:35px;
}

.form-heading{
  margin-bottom:28px;
}

.form-heading h3{
  font-family:Manrope,sans-serif;
  font-size:25px;
  margin-bottom:10px;
}

.form-heading p{
  color:var(--muted);
  font-size:12px;
  line-height:1.7;
}

.form-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:18px;
}

.form-field{
  display:flex;
  flex-direction:column;
  gap:9px;
}

.form-field.full{
  grid-column:1/-1;
}

.form-field label{
  color:#d4e5e0;
  font-size:11px;
  letter-spacing:.5px;
}

.form-field input,
.form-field select,
.form-field textarea{
  width:100%;
  background:#061b1a;
  border:1px solid rgba(150,230,218,.2);
  color:white;
  padding:14px;
  border-radius:2px;
  outline:none;
  font-size:12px;
}

.form-field input:focus,
.form-field select:focus,
.form-field textarea:focus{
  border-color:var(--teal);
}

.form-field select option{
  background:#061b1a;
}

.form-field textarea{
  resize:vertical;
  min-height:100px;
}

.form-submit{
  margin-top:22px;
  width:100%;
}

.form-message{
  display:none;
  color:var(--teal);
  font-size:12px;
  line-height:1.7;
  margin-top:15px;
}

/* =========================================================
   CTA BAND
========================================================= */

.cta-band{
  padding:85px 0;
  background:linear-gradient(110deg,#0c4944,#082724 60%,#061b1a);
  border-top:1px solid rgba(50,224,199,.12);
  border-bottom:1px solid rgba(50,224,199,.12);
  text-align:center;
  position:relative;
  overflow:hidden;
}

.cta-band:before,
.cta-band:after{
  content:"";
  position:absolute;
  width:500px;
  height:500px;
  border:1px solid rgba(50,224,199,.09);
  border-radius:50%;
  top:-250px;
}

.cta-band:before{left:-200px}
.cta-band:after{right:-200px}

.cta-band .section-heading{
  max-width:780px;
  margin:0 auto 22px;
}

.cta-band p{
  color:#c0d5d0;
  max-width:550px;
  margin:0 auto 30px;
  font-size:14px;
  line-height:1.8;
}

/* =========================================================
   FOOTER
========================================================= */

.footer{
  background:#03100f;
  padding:65px 0 25px;
}

.footer-main{
  display:grid;
  grid-template-columns:1.5fr 1fr 1fr 1fr;
  gap:45px;
  padding-bottom:45px;
}

.footer-about p{
  color:var(--muted);
  font-size:12px;
  line-height:1.9;
  margin-top:22px;
  max-width:320px;
}

.footer-column h4{
  font-size:11px;
  letter-spacing:2px;
  margin-bottom:22px;
}

.footer-column a{
  display:block;
  color:var(--muted);
  font-size:12px;
  margin:13px 0;
  transition:.2s;
}

.footer-column a:hover{
  color:var(--teal);
}

.footer-bottom{
  display:flex;
  justify-content:space-between;
  gap:20px;
  border-top:1px solid rgba(255,255,255,.08);
  padding-top:22px;
  color:#76948e;
  font-size:10px;
}

/* =========================================================
   REVEAL ANIMATIONS
========================================================= */

.reveal{
  opacity:0;
  transform:translateY(25px);
  transition:opacity .75s ease,transform .75s ease;
}

.reveal.visible{
  opacity:1;
  transform:translateY(0);
}

/* =========================================================
   RESPONSIVE
========================================================= */

@media(max-width:1050px){
  .nav-links{gap:17px}
  .nav-links>a{font-size:11px}
  .feature-layout{gap:45px}
  .experience-grid{grid-template-columns:repeat(2,1fr)}
  .safety-grid{grid-template-columns:repeat(2,1fr)}
  .footer-main{grid-template-columns:1fr 1fr}
}

@media(max-width:800px){
  .section{padding:85px 0}
  .section-header{display:block}
  .section-header .section-description{margin-top:20px}
  .expedition-grid{grid-template-columns:repeat(2,1fr)}
  .feature-layout{grid-template-columns:1fr}
  .feature-photo{min-height:440px}
  .feature-photo img{height:440px}
  .journal-grid{grid-template-columns:1fr 1fr}
  .journal-card:first-child{grid-column:1/-1}
  .testimonial-grid{grid-template-columns:1fr}
  .faq-layout{grid-template-columns:1fr;gap:35px}
  .booking-layout{grid-template-columns:1fr;gap:35px}
  .gallery-grid{grid-template-columns:1fr 1fr;grid-template-rows:220px 180px 180px}
  .gallery-item:first-child{grid-row:span 2}
  .trust-grid{grid-template-columns:1fr 1fr}
}

@media(max-width:680px){
  .header{padding:16px 0}
  .menu-toggle{display:block}
  .nav-links{
    display:none;
    position:fixed;
    top:74px;
    left:5%;
    right:5%;
    width:90%;
    max-height:calc(100vh - 100px);
    overflow:auto;
    background:rgba(5,25,23,.98);
    border:1px solid var(--line);
    padding:25px;
    flex-direction:column;
    align-items:stretch;
    gap:22px;
  }
  .nav-links.show{display:flex}
  .nav-links>a{font-size:13px}
  .nav-links .nav-book{text-align:center}
  .hero{min-height:740px;height:100svh}
  .hero h1{font-size:clamp(55px,15vw,85px);letter-spacing:-3px}
  .hero-content{padding-top:80px}
  .hero-text{font-size:13px}
  .hero-side-label{display:none}
  .hero-note{display:none}
  .hero-bottom{bottom:25px}
  .section-heading{letter-spacing:-1.5px}
  .expedition-grid{grid-template-columns:1fr}
  .expedition-image{height:270px}
  .experience-grid{grid-template-columns:1fr 1fr}
  .journal-grid{grid-template-columns:1fr}
  .journal-card:first-child{grid-column:auto}
  .journal-card{min-height:330px}
  .gallery-grid{grid-template-columns:1fr 1fr;grid-template-rows:200px 160px 160px}
  .gallery-item:first-child{grid-row:span 2}
  .booking-form{padding:24px}
  .form-grid{grid-template-columns:1fr}
  .form-field.full{grid-column:auto}
  .footer-main{grid-template-columns:1fr 1fr;gap:30px}
  .footer-bottom{flex-direction:column}
  .feature-badge{right:0}
}

@media(max-width:430px){
  .trust-grid{grid-template-columns:1fr 1fr;gap:20px 10px}
  .trust-item{justify-content:flex-start}
  .trust-item strong{font-size:10px}
  .trust-item small{font-size:9px}
  .experience-grid{grid-template-columns:1fr}
  .safety-grid{grid-template-columns:1fr}
  .feature-facts{gap:15px}
  .hero-actions .btn{width:100%}
  .slide-controls{gap:7px}
  .slide-arrow{width:31px;height:31px}
  .footer-main{grid-template-columns:1fr}
}
</style>
</head>

<body>

<!-- HEADER -->
<header class="header" id="header">
  <div class="container nav">
    <a href="#home" class="brand">
      ALPINE <span class="brand-accent">ASCENTS</span>
      <small>EXPLORE BEYOND</small>
    </a>

    <button class="menu-toggle" id="menuToggle" aria-label="Toggle navigation">☰</button>

    <nav class="nav-links" id="navLinks">
      <a href="#expeditions">Expeditions</a>
      <a href="#destinations">Destinations</a>
      <a href="#experiences">Experiences</a>
      <a href="#journal">Journal</a>
      <a href="#about">Our Story</a>
      <a href="#booking" class="nav-book">Plan Your Journey ↗</a>
    </nav>
  </div>
</header>

<!-- HERO -->
<section class="hero" id="home">

  <div class="hero-slideshow" id="heroSlideshow">
    <div class="hero-slide active"></div>
    <div class="hero-slide"></div>
    <div class="hero-slide"></div>
    <div class="hero-slide"></div>
  </div>

  <div class="hero-overlay"></div>

  <div class="container hero-content">
    <div class="hero-kicker">A world above the ordinary</div>

    <h1>
      Beyond<br>
      <span class="outline">the Summit.</span>
    </h1>

    <p class="hero-text">
      Discover extraordinary mountain landscapes, legendary trails,
      and unforgettable journeys. The world is vast. The mountains
      are calling. Your next chapter begins here.
    </p>

    <div class="hero-actions">
      <a href="#expeditions" class="btn btn-primary">Explore Expeditions ↗</a>
      <a href="#about" class="btn btn-outline">Discover Alpine Ascents</a>
    </div>
  </div>

  <div class="hero-side-label">THE ART OF EXPLORATION</div>

  <div class="hero-bottom">
    <div class="hero-note">CURATED MOUNTAIN EXPERIENCES · SINCE THE SPIRIT OF ADVENTURE</div>

    <div class="slide-controls">
      <span class="slide-number" id="slideNumber">01 / 04</span>

      <div class="slide-dots">
        <button class="slide-dot active" data-slide="0" aria-label="Slide 1"></button>
        <button class="slide-dot" data-slide="1" aria-label="Slide 2"></button>
        <button class="slide-dot" data-slide="2" aria-label="Slide 3"></button>
        <button class="slide-dot" data-slide="3" aria-label="Slide 4"></button>
      </div>

      <button class="slide-arrow" id="prevSlide" aria-label="Previous slide">←</button>
      <button class="slide-arrow" id="nextSlide" aria-label="Next slide">→</button>
    </div>
  </div>
</section>

<!-- TRUST STRIP -->
<div class="trust-strip">
  <div class="container trust-grid">
    <div class="trust-item">
      <div class="trust-symbol">✦</div>
      <div><strong>Thoughtfully Curated</strong><small>Meaningful journeys</small></div>
    </div>
    <div class="trust-item">
      <div class="trust-symbol">⌁</div>
      <div><strong>Expert Leadership</strong><small>Experience matters</small></div>
    </div>
    <div class="trust-item">
      <div class="trust-symbol">◈</div>
      <div><strong>Safety Conscious</strong><small>Responsible adventure</small></div>
    </div>
    <div class="trust-item">
      <div class="trust-symbol">♧</div>
      <div><strong>Nature First</strong><small>Leave a lighter footprint</small></div>
    </div>
  </div>
</div>

<!-- EXPEDITIONS -->
<section class="section section-dark" id="expeditions">
  <div class="container">

    <div class="section-header reveal">
      <div>
        <div class="section-label">Find your next adventure</div>
        <h2 class="section-heading">Journeys that<br><span>move you.</span></h2>
      </div>

      <p class="section-description">
        From iconic Himalayan routes to remote alpine landscapes,
        every expedition offers a different perspective on the world.
      </p>
    </div>

    <div class="expedition-grid">

      <article class="expedition-card reveal">
        <div class="expedition-image">
          <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1000&q=85" alt="Himalayan mountain peaks">
          <span class="expedition-tag">HIMALAYAS</span>
        </div>
        <div class="expedition-body">
          <h3>Everest Region</h3>
          <p>Explore breathtaking Himalayan landscapes, mountain villages, and the legendary trails of the Everest region.</p>
          <div class="expedition-meta"><span>14–18 DAYS</span><span>HIGH ALTITUDE</span></div>
          <a href="#booking" class="card-link">EXPLORE JOURNEY ↗</a>
        </div>
      </article>

      <article class="expedition-card reveal">
        <div class="expedition-image">
          <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=1000&q=85" alt="Snow covered alpine mountain">
          <span class="expedition-tag">KARAKORAM</span>
        </div>
        <div class="expedition-body">
          <h3>K2 & Karakoram</h3>
          <p>Discover the immense beauty of the Karakoram, home to dramatic peaks and remarkable glacial valleys.</p>
          <div class="expedition-meta"><span>18–25 DAYS</span><span>REMOTE REGION</span></div>
          <a href="#booking" class="card-link">EXPLORE JOURNEY ↗</a>
        </div>
      </article>

      <article class="expedition-card reveal">
        <div class="expedition-image">
          <img src="https://images.unsplash.com/photo-1464278533981-50106e6176b1?auto=format&fit=crop&w=1000&q=85" alt="Alpine mountain landscape">
          <span class="expedition-tag">THE ALPS</span>
        </div>
        <div class="expedition-body">
          <h3>Alpine Discovery</h3>
          <p>Experience classic alpine scenery, beautiful trails, and the timeless charm of Europe's mountain regions.</p>
          <div class="expedition-meta"><span>5–10 DAYS</span><span>SCENIC ROUTES</span></div>
          <a href="#booking" class="card-link">EXPLORE JOURNEY ↗</a>
        </div>
      </article>

      <article class="expedition-card reveal">
        <div class="expedition-image">
          <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1000&q=85" alt="Wide mountain landscape">
          <span class="expedition-tag">WILDERNESS</span>
        </div>
        <div class="expedition-body">
          <h3>Remote Wilderness</h3>
          <p>Step away from the familiar and explore quieter landscapes where nature sets the pace.</p>
          <div class="expedition-meta"><span>7–12 DAYS</span><span>WILDERNESS</span></div>
          <a href="#booking" class="card-link">EXPLORE JOURNEY ↗</a>
        </div>
      </article>

      <article class="expedition-card reveal">
        <div class="expedition-image">
          <img src="https://images.unsplash.com/photo-1464278533981-50106e6176b1?auto=format&fit=crop&w=1000&q=85" alt="Mountain trekking landscape">
          <span class="expedition-tag">TREKKING</span>
        </div>
        <div class="expedition-body">
          <h3>Mountain Trails</h3>
          <p>Walk through spectacular mountain scenery and discover the landscapes beyond the everyday.</p>
          <div class="expedition-meta"><span>4–9 DAYS</span><span>TRAIL JOURNEY</span></div>
          <a href="#booking" class="card-link">EXPLORE JOURNEY ↗</a>
        </div>
      </article>

      <article class="expedition-card reveal">
        <div class="expedition-image">
          <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=1000&q=85" alt="Mountain lake scenery">
          <span class="expedition-tag">LANDSCAPES</span>
        </div>
        <div class="expedition-body">
          <h3>Nature & Discovery</h3>
          <p>Reconnect with nature through carefully designed journeys across beautiful mountain regions.</p>
          <div class="expedition-meta"><span>3–7 DAYS</span><span>DISCOVERY</span></div>
          <a href="#booking" class="card-link">EXPLORE JOURNEY ↗</a>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- FEATURED DESTINATION -->
<section class="section" id="destinations">
  <div class="container feature-layout">

    <div class="feature-photo reveal">
      <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1200&q=90" alt="Majestic snow covered mountain">
      <div class="feature-badge">THE<br>HIMALAYAS<small>WHERE THE WORLD RISES</small></div>
    </div>

    <div class="feature-copy reveal">
      <div class="section-label">Featured destination</div>
      <h2 class="section-heading">A world of<br><span>high places.</span></h2>

      <p class="section-description">
        The Himalayas are a world of their own. Towering peaks,
        ancient cultures, vast glaciers, and trails that lead into
        some of the most extraordinary landscapes on Earth.
      </p>

      <p class="section-description">
        Discover the beauty of the mountains through a journey
        shaped by thoughtful planning, respect for local communities,
        and a deep appreciation for the natural world.
      </p>

      <div class="feature-facts">
        <div class="feature-fact"><strong>8,000m+</strong><small>Legendary high peaks</small></div>
        <div class="feature-fact"><strong>Everlasting</strong><small>Mountain inspiration</small></div>
        <div class="feature-fact"><strong>Wild</strong><small>Unforgettable landscapes</small></div>
        <div class="feature-fact"><strong>Unique</strong><small>Culture and heritage</small></div>
      </div>

      <a href="#booking" class="btn btn-primary">Discover the Himalayas ↗</a>
    </div>

  </div>
</section>

<!-- EXPERIENCE TYPES -->
<section class="section section-dark" id="experiences">
  <div class="container">

    <div class="section-header reveal">
      <div>
        <div class="section-label">Find your style</div>
        <h2 class="section-heading">More than a<br><span>destination.</span></h2>
      </div>
      <p class="section-description">
        Every traveler has a different reason to explore.
        Find the experience that speaks to you.
      </p>
    </div>

    <div class="experience-grid">

      <article class="experience-card reveal">
        <div class="experience-icon">⌁</div>
        <h3>Mountain Trekking</h3>
        <p>Discover scenic routes, highland trails, and the remarkable beauty of mountain landscapes.</p>
      </article>

      <article class="experience-card reveal">
        <div class="experience-icon">△</div>
        <h3>Alpine Adventures</h3>
        <p>Explore classic alpine environments with thoughtful preparation and experienced leadership.</p>
      </article>

      <article class="experience-card reveal">
        <div class="experience-icon">✧</div>
        <h3>Nature Discovery</h3>
        <p>Slow down, explore, and experience the quiet wonder of the natural world.</p>
      </article>

      <article class="experience-card reveal">
        <div class="experience-icon">◈</div>
        <h3>Private Journeys</h3>
        <p>Discover a journey shaped around your interests, travel style, and sense of adventure.</p>
      </article>

    </div>
  </div>
</section>

<!-- OUR STORY -->
<section class="section" id="about">
  <div class="container feature-layout">

    <div class="feature-copy reveal">
      <div class="section-label">The Alpine Ascents philosophy</div>
      <h2 class="section-heading">Explore with<br><span>intention.</span></h2>

      <p class="section-description">
        Alpine Ascents is built around the idea that the best
        journeys are about more than reaching a destination.
        They are about the people, the landscapes, and the moments
        that stay with you long after the journey ends.
      </p>

      <p class="section-description">
        Our philosophy brings together thoughtful planning,
        appreciation for mountain environments, and a commitment
        to responsible exploration.
      </p>

      <div class="feature-facts">
        <div class="feature-fact"><strong>Purpose</strong><small>Every journey has meaning</small></div>
        <div class="feature-fact"><strong>Respect</strong><small>Nature and communities</small></div>
        <div class="feature-fact"><strong>Curiosity</strong><small>Discover the unfamiliar</small></div>
        <div class="feature-fact"><strong>Connection</strong><small>People and landscapes</small></div>
      </div>

      <a href="#journal" class="btn btn-dark">Read Our Journal ↗</a>
    </div>

    <div class="feature-photo reveal">
      <img src="https://images.unsplash.com/photo-1464278533981-50106e6176b1?auto=format&fit=crop&w=1200&q=90" alt="Alpine mountain range">
      <div class="feature-badge">EXPLORE<br>BEYOND<small>THE ORDINARY</small></div>
    </div>

  </div>
</section>

<!-- JOURNAL -->
<section class="section section-dark" id="journal">
  <div class="container">

    <div class="section-header reveal">
      <div>
        <div class="section-label">Stories from the mountains</div>
        <h2 class="section-heading">The mountain<br><span>journal.</span></h2>
      </div>
      <p class="section-description">
        Explore the history, landscapes, and culture that make
        the world's mountains so extraordinary.
      </p>
    </div>

    <div class="journal-grid">

      <article class="journal-card reveal">
        <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1000&q=85" alt="Himalayan peaks">
        <div class="journal-content">
          <div class="journal-category">MOUNTAIN HISTORY</div>
          <h3>The legacy of the world's highest peaks</h3>
          <p>Discover the history of exploration and the enduring fascination with the world's great mountains.</p>
        </div>
      </article>

      <article class="journal-card reveal">
        <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=900&q=85" alt="Glacier mountain">
        <div class="journal-content">
          <div class="journal-category">NATURE & SCIENCE</div>
          <h3>A world shaped by ice</h3>
          <p>Explore the remarkable landscapes created by glaciers and the changing mountain environment.</p>
        </div>
      </article>

      <article class="journal-card reveal">
        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=85" alt="Mountain wilderness">
        <div class="journal-content">
          <div class="journal-category">CULTURE & PEOPLE</div>
          <h3>Life beyond the trail</h3>
          <p>Learn about the people, traditions, and communities connected to the mountains.</p>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- SAFETY -->
<section class="section" id="safety">
  <div class="container">

    <div class="section-header reveal">
      <div>
        <div class="section-label">Responsible exploration</div>
        <h2 class="section-heading">Respect the<br><span>mountains.</span></h2>
      </div>
      <p class="section-description">
        The mountains deserve care and respect. Responsible
        exploration begins with preparation, awareness, and
        an understanding of the environment.
      </p>
    </div>

    <div class="safety-grid">

      <article class="safety-card reveal">
        <div class="safety-number">01 / PREPARATION</div>
        <h3>Thoughtful Planning</h3>
        <p>Understand the journey, terrain, conditions, and expectations before setting out.</p>
      </article>

      <article class="safety-card reveal">
        <div class="safety-number">02 / LEADERSHIP</div>
        <h3>Experienced Guidance</h3>
        <p>Knowledgeable leadership and informed decisions matter in changing mountain environments.</p>
      </article>

      <article class="safety-card reveal">
        <div class="safety-number">03 / WELLBEING</div>
        <h3>Safety Conscious</h3>
        <p>Respect personal limits, changing conditions, and the importance of responsible choices.</p>
      </article>

      <article class="safety-card reveal">
        <div class="safety-number">04 / ENVIRONMENT</div>
        <h3>Leave No Trace</h3>
        <p>Care for the natural world and respect the communities that call mountain regions home.</p>
      </article>

    </div>
  </div>
</section>

<!-- GALLERY -->
<section class="section section-dark" id="gallery">
  <div class="container">

    <div class="section-header reveal">
      <div>
        <div class="section-label">The world beyond</div>
        <h2 class="section-heading">A glimpse of<br><span>the extraordinary.</span></h2>
      </div>
      <p class="section-description">
        Landscapes that inspire curiosity, invite discovery,
        and remind us how vast the world can be.
      </p>
    </div>

    <div class="gallery-grid">

      <div class="gallery-item reveal">
        <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1100&q=85" alt="Mountain landscape">
        <div class="gallery-caption">THE GREAT PEAKS</div>
      </div>

      <div class="gallery-item reveal">
        <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=900&q=85" alt="Snowy mountain">
        <div class="gallery-caption">WINTER WORLDS</div>
      </div>

      <div class="gallery-item reveal">
        <img src="https://images.unsplash.com/photo-1464278533981-50106e6176b1?auto=format&fit=crop&w=900&q=85" alt="Alpine scenery">
        <div class="gallery-caption">ALPINE LANDSCAPES</div>
      </div>

      <div class="gallery-item reveal">
        <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=85" alt="Mountain wilderness">
        <div class="gallery-caption">WILDERNESS</div>
      </div>

      <div class="gallery-item reveal">
        <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=900&q=85" alt="Mountain lake">
        <div class="gallery-caption">NATURE'S STILLNESS</div>
      </div>

    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="section" id="testimonials">
  <div class="container">

    <div class="section-header reveal">
      <div>
        <div class="section-label">Words from explorers</div>
        <h2 class="section-heading">Journeys worth<br><span>remembering.</span></h2>
      </div>
      <p class="section-description">
        Every mountain journey leaves a story.
        Here are a few words inspired by the spirit of exploration.
      </p>
    </div>

    <div class="testimonial-grid">

      <article class="testimonial reveal">
        <div class="stars">★★★★★</div>
        <blockquote>
          “The mountains have a way of changing your perspective.
          The landscape, the quiet, and the sense of discovery
          made this journey unforgettable.”
        </blockquote>
        <div class="testimonial-person">
          <div class="person-avatar">A</div>
          <div><strong>Alex Morgan</strong><small>Mountain Explorer</small></div>
        </div>
      </article>

      <article class="testimonial reveal">
        <div class="stars">★★★★★</div>
        <blockquote>
          “A beautiful reminder that adventure is about the
          journey itself. The mountain scenery was extraordinary
          and every moment felt meaningful.”
        </blockquote>
        <div class="testimonial-person">
          <div class="person-avatar">S</div>
          <div><strong>Sarah Williams</strong><small>Adventure Traveler</small></div>
        </div>
      </article>

      <article class="testimonial reveal">
        <div class="stars">★★★★★</div>
        <blockquote>
          “The experience brought together nature, discovery,
          and a deeper appreciation for the mountains.
          It is a journey I will always remember.”
        </blockquote>
        <div class="testimonial-person">
          <div class="person-avatar">J</div>
          <div><strong>James Carter</strong><small>Nature Enthusiast</small></div>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- FAQ -->
<section class="section section-dark" id="faq">
  <div class="container faq-layout">

    <div class="reveal">
      <div class="section-label">A few helpful answers</div>
      <h2 class="section-heading">Before you<br><span>set out.</span></h2>
      <p class="section-description" style="margin-top:25px">
        Planning a mountain journey can bring questions.
        Here are some useful things to consider before your adventure.
      </p>
      <a href="#booking" class="btn btn-primary" style="margin-top:28px">Ask About a Journey ↗</a>
    </div>

    <div class="faq-list reveal">

      <div class="faq-item">
        <button class="faq-question">
          <span>How do I choose the right expedition?</span>
          <span>+</span>
        </button>
        <div class="faq-answer">
          <p>Consider your interests, experience, fitness, available time, and the type of mountain environment you want to explore. Every journey has different expectations and requirements.</p>
        </div>
      </div>

      <div class="faq-item">
        <button class="faq-question">
          <span>What should I know before a high-altitude journey?</span>
          <span>+</span>
        </button>
        <div class="faq-answer">
          <p>High-altitude environments require careful preparation and awareness. Learn about the route, weather, acclimatization, equipment, and the importance of following qualified guidance.</p>
        </div>
      </div>

      <div class="faq-item">
        <button class="faq-question">
          <span>Can I inquire about a private journey?</span>
          <span>+</span>
        </button>
        <div class="faq-answer">
          <p>Yes. You can use the inquiry form below to share your destination, preferred dates, and travel interests. A real booking team would need to confirm the details separately.</p>
        </div>
      </div>

      <div class="faq-item">
        <button class="faq-question">
          <span>What happens after I submit an inquiry?</span>
          <span>+</span>
        </button>
        <div class="faq-answer">
          <p>This demo website displays an inquiry confirmation. A live website would connect the form to an email service, database, or booking platform to process requests.</p>
        </div>
      </div>

      <div class="faq-item">
        <button class="faq-question">
          <span>Are the expeditions listed here bookable?</span>
          <span>+</span>
        </button>
        <div class="faq-answer">
          <p>This is a front-end website project. The expedition cards and inquiry form are demonstration features; actual schedules, prices, availability, and bookings have not been connected.</p>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- BOOKING -->
<section class="section booking-section" id="booking">
  <div class="container booking-layout">

    <div class="booking-copy reveal">
      <div class="section-label">Start your journey</div>
      <h2 class="section-heading">Your next<br><span>adventure.</span></h2>

      <p>
        Every great journey begins with a conversation.
        Tell us what inspires you, where you want to go,
        and what kind of mountain experience you are looking for.
      </p>

      <p>
        From the first idea to the final details, let your
        next journey begin with a sense of possibility.
      </p>

      <div class="booking-contact">
        <small>EXPEDITION INQUIRIES</small>
        <strong>Share your journey with us ↗</strong>
      </div>
    </div>

    <form class="booking-form reveal" id="bookingForm">

      <div class="form-heading">
        <h3>Plan an Expedition</h3>
        <p>Complete the inquiry form to start exploring your options.</p>
      </div>

      <div class="form-grid">

        <div class="form-field">
          <label for="firstName">First Name</label>
          <input type="text" id="firstName" name="firstName" placeholder="Your first name" required>
        </div>

        <div class="form-field">
          <label for="lastName">Last Name</label>
          <input type="text" id="lastName" name="lastName" placeholder="Your last name" required>
        </div>

        <div class="form-field">
          <label for="email">Email Address</label>
          <input type="email" id="email" name="email" placeholder="you@example.com" required>
        </div>

        <div class="form-field">
          <label for="destination">Destination</label>
          <select id="destination" name="destination" required>
            <option value="">Choose destination</option>
            <option>Everest Region</option>
            <option>K2 & Karakoram</option>
            <option>The Alps</option>
            <option>Remote Wilderness</option>
            <option>Mountain Trekking</option>
            <option>Private Journey</option>
            <option>Other Destination</option>
          </select>
        </div>

        <div class="form-field">
          <label for="travelDate">Preferred Month</label>
          <input type="month" id="travelDate" name="travelDate">
        </div>

        <div class="form-field">
          <label for="groupSize">Group Size</label>
          <select id="groupSize" name="groupSize">
            <option>1 traveler</option>
            <option>2 travelers</option>
            <option>3–5 travelers</option>
            <option>6–10 travelers</option>
            <option>10+ travelers</option>
          </select>
        </div>

        <div class="form-field full">
          <label for="experience">Tell Us About Your Journey</label>
          <textarea id="experience" name="experience" placeholder="Your interests, experience, questions, or anything else you'd like to share..."></textarea>
        </div>

      </div>

      <button type="submit" class="btn btn-primary form-submit">
        Send Expedition Inquiry ↗
      </button>

      <div class="form-message" id="formMessage">
        Thanks for your interest! This is a demo form. No inquiry has been sent to a real booking team.
      </div>

    </form>
  </div>
</section>

<!-- FINAL CTA -->
<section class="cta-band">
  <div class="container reveal">
    <div class="section-label" style="justify-content:center">The world is waiting</div>
    <h2 class="section-heading">Find your own<br><span>higher ground.</span></h2>
    <p>
      Go beyond the familiar. Discover the landscapes,
      stories, and moments that make every journey extraordinary.
    </p>
    <a href="#expeditions" class="btn btn-primary">Explore the Expeditions ↗</a>
  </div>
</section>

<!-- FOOTER -->
<footer class="footer">
  <div class="container">

    <div class="footer-main">

      <div class="footer-about">
        <a href="#home" class="brand">
          ALPINE <span class="brand-accent">ASCENTS</span>
          <small>EXPLORE BEYOND</small>
        </a>
        <p>
          A mountain expedition concept built around discovery,
          thoughtful journeys, and a deep appreciation for the
          world's extraordinary landscapes.
        </p>
      </div>

      <div class="footer-column">
        <h4>EXPLORE</h4>
        <a href="#expeditions">Expeditions</a>
        <a href="#destinations">Destinations</a>
        <a href="#experiences">Experiences</a>
        <a href="#gallery">Gallery</a>
      </div>

      <div class="footer-column">
        <h4>DISCOVER</h4>
        <a href="#about">Our Story</a>
        <a href="#journal">Mountain Journal</a>
        <a href="#safety">Safety & Responsibility</a>
        <a href="#faq">Frequently Asked Questions</a>
      </div>

      <div class="footer-column">
        <h4>YOUR JOURNEY</h4>
        <a href="#booking">Plan an Expedition</a>
        <a href="#booking">Private Journeys</a>
        <a href="#booking">Expedition Inquiry</a>
      </div>

    </div>

    <div class="footer-bottom">
      <span>© 2026 Alpine Ascents. All rights reserved.</span>
      <span>EXPLORE BEYOND THE ORDINARY.</span>
    </div>

  </div>
</footer>

<script>
/* =========================================================
   NAVIGATION
========================================================= */

const header = document.getElementById("header");
const menuToggle = document.getElementById("menuToggle");
const navLinks = document.getElementById("navLinks");

window.addEventListener("scroll", () => {
  header.classList.toggle("scrolled", window.scrollY > 45);
});

menuToggle.addEventListener("click", () => {
  navLinks.classList.toggle("show");
  document.body.classList.toggle("menu-open");
  menuToggle.textContent = navLinks.classList.contains("show") ? "×" : "☰";
});

document.querySelectorAll("#navLinks a").forEach(link => {
  link.addEventListener("click", () => {
    navLinks.classList.remove("show");
    document.body.classList.remove("menu-open");
    menuToggle.textContent = "☰";
  });
});

/* =========================================================
   AUTOMATIC HERO IMAGE SLIDESHOW
========================================================= */

const slides = document.querySelectorAll(".hero-slide");
const dots = document.querySelectorAll(".slide-dot");
const slideNumber = document.getElementById("slideNumber");
const nextSlideButton = document.getElementById("nextSlide");
const prevSlideButton = document.getElementById("prevSlide");

let currentSlide = 0;
let slideshowTimer;

function showSlide(index){
  currentSlide = (index + slides.length) % slides.length;

  slides.forEach((slide, i) => {
    slide.classList.toggle("active", i === currentSlide);
  });

  dots.forEach((dot, i) => {
    dot.classList.toggle("active", i === currentSlide);
  });

  slideNumber.textContent =
    String(currentSlide + 1).padStart(2, "0") +
    " / " +
    String(slides.length).padStart(2, "0");
}

function nextSlide(){
  showSlide(currentSlide + 1);
}

function previousSlide(){
  showSlide(currentSlide - 1);
}

function restartSlideshow(){
  clearInterval(slideshowTimer);
  slideshowTimer = setInterval(nextSlide, 6000);
}

nextSlideButton.addEventListener("click", () => {
  nextSlide();
  restartSlideshow();
});

prevSlideButton.addEventListener("click", () => {
  previousSlide();
  restartSlideshow();
});

dots.forEach(dot => {
  dot.addEventListener("click", () => {
    showSlide(Number(dot.dataset.slide));
    restartSlideshow();
  });
});

showSlide(0);
restartSlideshow();

/* =========================================================
   SCROLL REVEAL ANIMATION
========================================================= */

const revealObserver = new IntersectionObserver((entries, observer) => {
  entries.forEach(entry => {
    if(entry.isIntersecting){
      entry.target.classList.add("visible");
      observer.unobserve(entry.target);
    }
  });
}, {
  threshold:0.12
});

document.querySelectorAll(".reveal").forEach(element => {
  revealObserver.observe(element);
});

/* =========================================================
   FAQ ACCORDION
========================================================= */

document.querySelectorAll(".faq-question").forEach(button => {
  button.addEventListener("click", () => {
    const faqItem = button.parentElement;
    const answer = faqItem.querySelector(".faq-answer");
    const isOpen = faqItem.classList.contains("open");

    document.querySelectorAll(".faq-item").forEach(item => {
      item.classList.remove("open");
      item.querySelector(".faq-answer").style.maxHeight = null;
    });

    if(!isOpen){
      faqItem.classList.add("open");
      answer.style.maxHeight = answer.scrollHeight + "px";
    }
  });
});

/* =========================================================
   DEMO BOOKING FORM
========================================================= */

const bookingForm = document.getElementById("bookingForm");
const formMessage = document.getElementById("formMessage");

bookingForm.addEventListener("submit", event => {
  event.preventDefault();

  if(!bookingForm.checkValidity()){
    bookingForm.reportValidity();
    return;
  }

  formMessage.style.display = "block";
  formMessage.textContent =
    "Thank you for your interest! This is a demo form. " +
    "No inquiry has been sent to a real booking team.";

  bookingForm.reset();
});
</script>

</body>
</html>

