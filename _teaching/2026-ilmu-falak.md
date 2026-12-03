
---
title: "Ilmu Falak"
collection: teaching
type: "Undergraduate Course"
field: "Islamic Astronomy"
permalink: /teaching/2026-ilmu-falak
venue: "UIN Jurai Siwo Lampung"
date: 2026-08-01
location: "Metro, Lampung, Indonesia"
description: "Undergraduate course on Islamic astronomy, including celestial coordinates, qibla direction, prayer times, lunar observation, hisab-rukyat, and Hijri calendar determination."
---

<style>

/* =====================================================
   ISLAMIC ASTRONOMY LEARNING WORKFLOW
===================================================== */

.falak-workflow {
  display: flex;
  align-items: stretch;
  gap: 0.65rem;
  margin: 1.5rem 0 2.2rem 0;
  overflow-x: auto;
  padding-bottom: 0.4rem;
}

.falak-step {
  flex: 1 1 155px;
  min-width: 150px;
  border: 1px solid rgba(127, 127, 127, 0.28);
  border-radius: 12px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
}

.falak-number {
  width: 30px;
  height: 30px;
  border: 1px solid currentColor;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.82rem;
  font-weight: 700;
  opacity: 0.8;
}

.falak-step strong {
  font-size: 0.92rem;
  line-height: 1.35;
}

.falak-step span {
  font-size: 0.78rem;
  line-height: 1.5;
  opacity: 0.75;
}

.falak-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  opacity: 0.5;
}

@media (max-width: 900px) {

  .falak-workflow {
    flex-direction: column;
  }

  .falak-step {
    min-width: 0;
  }

  .falak-arrow {
    transform: rotate(90deg);
    height: 20px;
  }

}


/* =====================================================
   AUTOMATIC LECTURE GALLERY
===================================================== */

.falak-gallery {
  position: relative;
  width: 100%;
  margin: 1.2rem 0 0.8rem;
}

.falak-gallery-window {
  width: 100%;
  overflow: hidden;
  border-radius: 8px;
}

.falak-gallery-track {
  display: flex;
  gap: 15px;
  transition: transform 0.65s ease-in-out;
  will-change: transform;
}

.falak-gallery-slide {
  flex: 0 0 calc((100% - 30px) / 3);
  min-width: 0;
  box-sizing: border-box;
}

.falak-gallery-slide a {
  display: block;
  overflow: hidden;
  border-radius: 8px;
  cursor: zoom-in;
  text-decoration: none !important;
}

.falak-gallery-slide img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 8px;
  display: block;

  transition:
    transform 0.35s ease,
    filter 0.35s ease;
}

.falak-gallery-slide a:hover img {
  transform: scale(1.04);
  filter: brightness(1.08);
}


/* =====================================================
   GALLERY NAVIGATION BUTTONS
===================================================== */

.falak-gallery-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);

  width: 36px;
  height: 36px;

  display: flex;
  align-items: center;
  justify-content: center;

  border: none;
  border-radius: 50%;

  background: rgba(0, 0, 0, 0.60);
  color: #ffffff;

  font-size: 18px;
  cursor: pointer;

  z-index: 5;

  transition: background 0.25s ease;
}

.falak-gallery-arrow:hover {
  background: rgba(0, 0, 0, 0.88);
}

.falak-gallery-prev {
  left: 9px;
}

.falak-gallery-next {
  right: 9px;
}


/* =====================================================
   GALLERY INDICATORS
===================================================== */

.falak-gallery-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;

  gap: 12px;
  margin: 0.9rem 0 0.6rem;
}

.falak-gallery-dots {
  display: flex;
  align-items: center;
  gap: 7px;
}

.falak-gallery-dot {
  width: 8px;
  height: 8px;
  padding: 0;

  border: none;
  border-radius: 50%;

  background: #999999;
  opacity: 0.55;

  cursor: pointer;
  transition: all 0.25s ease;
}

.falak-gallery-dot.active {
  width: 20px;
  border-radius: 5px;
  background: #00b8d9;
  opacity: 1;
}

.falak-gallery-pause {
  padding: 4px 10px;

  border: 1px solid rgba(127, 127, 127, 0.45);
  border-radius: 5px;

  background: transparent;
  color: inherit;

  font-size: 0.7rem;
  cursor: pointer;
}

.falak-gallery-pause:hover {
  color: #00b8d9;
  border-color: #00b8d9;
}

.falak-gallery-caption {
  margin: 0.6rem 0 2rem;

  text-align: center;
  font-size: 0.75rem;
  line-height: 1.6;

  opacity: 0.72;
}


/* =====================================================
   FULLSCREEN PHOTO LIGHTBOX
===================================================== */

.falak-lightbox {
  position: fixed;
  inset: 0;

  display: flex;
  align-items: center;
  justify-content: center;

  background: rgba(0, 0, 0, 0.95);

  padding: 35px;
  box-sizing: border-box;

  z-index: 99999;
}

.falak-lightbox[hidden] {
  display: none !important;
}

.falak-lightbox img {
  display: block;
  max-width: 88vw;
  max-height: 82vh;

  width: auto;
  height: auto;

  object-fit: contain;
  border-radius: 6px;
}

.falak-lightbox-close {
  position: absolute;
  top: 12px;
  right: 25px;

  background: transparent;
  border: none;
  color: #ffffff;

  font-size: 38px;
  line-height: 1;
  cursor: pointer;
}

.falak-lightbox-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);

  width: 42px;
  height: 42px;

  display: flex;
  align-items: center;
  justify-content: center;

  background: rgba(255, 255, 255, 0.16);
  color: #ffffff;

  border: none;
  border-radius: 50%;

  font-size: 22px;
  cursor: pointer;
}

.falak-lightbox-arrow:hover {
  background: rgba(255, 255, 255, 0.35);
}

.falak-lightbox-prev {
  left: 15px;
}

.falak-lightbox-next {
  right: 15px;
}

.falak-lightbox-counter {
  position: absolute;
  bottom: 18px;
  left: 50%;

  transform: translateX(-50%);

  color: #ffffff;
  font-size: 0.8rem;
  opacity: 0.85;
}


/* =====================================================
   RESPONSIVE GALLERY
===================================================== */

@media (max-width: 768px) {

  .falak-gallery-slide {
    flex-basis: calc((100% - 15px) / 2);
  }

  .falak-gallery-slide img {
    height: 170px;
  }

}

@media (max-width: 480px) {

  .falak-gallery-slide {
    flex-basis: 100%;
  }

  .falak-gallery-slide img {
    height: 220px;
  }

  .falak-gallery-arrow {
    width: 30px;
    height: 30px;
    font-size: 15px;
  }

  .falak-lightbox {
    padding: 12px;
  }

  .falak-lightbox img {
    max-width: 95vw;
    max-height: 80vh;
  }

  .falak-lightbox-arrow {
    width: 32px;
    height: 32px;
    font-size: 16px;
  }

}

@media (prefers-reduced-motion: reduce) {

  .falak-gallery-track,
  .falak-gallery-slide img {
    transition: none;
  }

}

</style>


{% include teaching-navigation.html position="top" %}


## Course Overview

Undergraduate course on **Ilmu Falak (Islamic Astronomy)** and its application to Islamic religious practices.

The course examines the astronomical foundations of **qibla direction, prayer times, Hijri calendar determination, hisab and rukyat, crescent visibility, solar and lunar phenomena, celestial coordinates, and observational astronomy**.

It also introduces contemporary developments in astronomical instrumentation, digital imaging, and the use of astronomical evidence in Islamic legal reasoning. Through conceptual study, calculation, observation, and practicum activities, students develop an integrated understanding of classical Ilmu Falak and contemporary astronomical methods.


## Course Information

<div style="overflow-x:auto;">

<table style="width:100%; border-collapse:collapse;">
  <tbody>

    <tr>
      <td style="width:30%;"><strong>Course Level</strong></td>
      <td>Undergraduate Course</td>
    </tr>

    <tr>
      <td><strong>Field</strong></td>
      <td>Islamic Astronomy</td>
    </tr>

    <tr>
      <td><strong>Institution</strong></td>
      <td>UIN Jurai Siwo Lampung</td>
    </tr>

    <tr>
      <td><strong>Location</strong></td>
      <td>Metro, Lampung, Indonesia</td>
    </tr>

    <tr>
      <td><strong>Academic Year</strong></td>
      <td>2026</td>
    </tr>

    <tr>
      <td><strong>Primary Areas</strong></td>
      <td>
        Qibla Direction · Prayer Times · Hijri Calendar · Hisab–Rukyat ·
        Crescent Visibility · Astronomical Observation · Digital Imaging
      </td>
    </tr>

  </tbody>
</table>

</div>


## Islamic Astronomy Learning Workflow

<div class="falak-workflow">

  <div class="falak-step">
    <div class="falak-number">1</div>
    <strong>Astronomical Foundations</strong>
    <span>
      Earth–Moon–Sun system, celestial sphere, coordinates,
      apparent motions, horizon, equator, and ecliptic.
    </span>
  </div>

  <div class="falak-arrow">→</div>

  <div class="falak-step">
    <div class="falak-number">2</div>
    <strong>Astronomical Calculation</strong>
    <span>
      Qibla azimuth, prayer times, lunar position,
      conjunction, elongation, altitude, and related calculations.
    </span>
  </div>

  <div class="falak-arrow">→</div>

  <div class="falak-step">
    <div class="falak-number">3</div>
    <strong>Observation</strong>
    <span>
      Field observation of qibla direction, prayer-time phenomena,
      crescent visibility, eclipses, and other celestial events.
    </span>
  </div>

  <div class="falak-arrow">→</div>

  <div class="falak-step">
    <div class="falak-number">4</div>
    <strong>Digital Imaging</strong>
    <span>
      Use of telescopes, cameras, CCD/CMOS sensors,
      astronomical photography, and image documentation.
    </span>
  </div>

  <div class="falak-arrow">→</div>

  <div class="falak-step">
    <div class="falak-number">5</div>
    <strong>Quantitative Analysis</strong>
    <span>
      Image processing, photometric analysis, contrast,
      sky brightness, and observational data evaluation.
    </span>
  </div>

  <div class="falak-arrow">→</div>

  <div class="falak-step">
    <div class="falak-number">6</div>
    <strong>Astronomical Interpretation</strong>
    <span>
      Evaluate astronomical evidence, visibility criteria,
      observational uncertainty, and scientific implications.
    </span>
  </div>

  <div class="falak-arrow">→</div>

  <div class="falak-step">
    <div class="falak-number">7</div>
    <strong>Islamic Legal Application</strong>
    <span>
      Relate astronomical evidence to hisab–rukyat,
      Hijri calendar determination, religious practice,
      and Islamic legal reasoning.
    </span>
  </div>

</div>


## Course Learning Outcomes

By the end of the course, students are expected to be able to:

1. Explain the fundamental concepts, scope, historical development, and position of Ilmu Falak within Islamic studies.
2. Apply basic astronomical concepts and celestial coordinate systems to problems in Islamic astronomy.
3. Calculate and verify qibla direction using spherical astronomy and relevant observational instruments.
4. Explain and calculate the astronomical foundations of Islamic prayer times.
5. Analyze the principles of Hijri calendar determination, including *hisab*, *rukyat*, conjunction, elongation, crescent altitude, and lunar visibility.
6. Conduct basic astronomical observations and document crescent, solar, and lunar phenomena systematically.
7. Evaluate contemporary crescent-visibility criteria and problems related to Hijri calendar unification.
8. Integrate astronomical evidence with Islamic legal reasoning in contemporary Ilmu Falak.


## Course Materials

<div style="overflow-x:auto;">

<table style="width:100%; border-collapse:collapse;">

  <thead>
    <tr>
      <th style="text-align:center; width:8%;">Meeting</th>
      <th style="text-align:left; width:52%;">Topic</th>
      <th style="text-align:center; width:20%;">Material</th>
      <th style="text-align:center; width:20%;">Download</th>
    </tr>
  </thead>

  <tbody>

    <tr>
      <td style="text-align:center;">1</td>
      <td>
        <strong>Pengantar Ilmu Falak</strong><br>
        Ruang lingkup Ilmu Falak; sejarah perkembangan; kedudukan Ilmu Falak dalam studi Islam; hubungan astronomi dan fikih.
      </td>
      <td style="text-align:center;">PPT / PDF</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">2</td>
      <td>
        <strong>Dasar-Dasar Astronomi untuk Ilmu Falak</strong><br>
        Sistem Bumi-Bulan-Matahari; bola langit; gerak semu harian dan tahunan; horizon; ekuator; ekliptika; dan dasar-dasar astronomi yang digunakan dalam Ilmu Falak.
      </td>
      <td style="text-align:center;">PDF</td>
      <td style="text-align:center;">
        <a href="/files/teaching/ilmu-falak/01-Sistem%20Bumi-Bulan-Matahari.pdf"
           target="_blank"
           rel="noopener noreferrer">
          <strong>Download PDF</strong>
        </a>
      </td>
    </tr>

    <tr>
      <td style="text-align:center;">3</td>
      <td>
        <strong>Koordinat Geografis dan Astronomis</strong><br>
        Sistem koordinat Bumi dan langit; lintang; bujur; deklinasi; asensio rekta; sudut waktu; azimut; altitude; dan penerapannya dalam perhitungan falak.
      </td>
      <td style="text-align:center;">PDF</td>
      <td style="text-align:center;">
        <a href="/files/teaching/ilmu-falak/02-Sistem%20Koordinat%20Bumi%20dan%20Langit.pdf"
           target="_blank"
           rel="noopener noreferrer">
          <strong>Download PDF</strong>
        </a>
      </td>
    </tr>

    <tr>
      <td style="text-align:center;">4</td>
      <td>
        <strong>Penentuan Arah Kiblat</strong><br>
        Konsep kiblat; segitiga bola; azimut kiblat; metode trigonometri bola; rashdul qiblah; kompas; teodolit; GPS; dan aplikasi digital.
      </td>
      <td style="text-align:center;">PDF</td>
      <td style="text-align:center;">
        <a href="/files/teaching/ilmu-falak/03-Segi%20Tiga%20Bola%20dan%20Penentuan%20Arah%20Kiblat.pdf"
           target="_blank"
           rel="noopener noreferrer">
          <strong>Download PDF</strong>
        </a>
      </td>
    </tr>

    <tr>
      <td style="text-align:center;">5</td>
      <td>
        <strong>Praktik Pengukuran Arah Kiblat</strong><br>
        Simulasi dan praktik penentuan arah kiblat menggunakan metode astronomis dan instrumen lapangan.
      </td>
      <td style="text-align:center;">Practicum</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">6</td>
      <td>
        <strong>Waktu Salat</strong><br>
        Dasar astronomis waktu Zuhur, Asar, Magrib, Isya, dan Subuh; deklinasi Matahari; equation of time; tinggi Matahari; serta perhitungan waktu salat.
      </td>
      <td style="text-align:center;">PDF</td>
      <td style="text-align:center;">
        <a href="/files/teaching/ilmu-falak/04-Astronomi%20Penentuan%20Waktu%20Shalat.pdf"
           target="_blank"
           rel="noopener noreferrer">
          <strong>Download PDF</strong>
        </a>
      </td>
    </tr>

    <tr>
      <td style="text-align:center;">7</td>
      <td>
        <strong>Praktik Perhitungan dan Verifikasi Waktu Salat</strong><br>
        Perhitungan manual dan digital; koreksi geografis; observasi; serta verifikasi jadwal waktu salat.
      </td>
      <td style="text-align:center;">Practicum</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">8</td>
      <td>
        <strong>Ujian Tengah Semester (UTS)</strong><br>
        Evaluasi konsep dasar, arah kiblat, dan waktu salat melalui tes atau praktik terstruktur.
      </td>
      <td style="text-align:center;">Assessment</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">9</td>
      <td>
        <strong>Kalender Hijriah dan Sistem Penanggalan</strong><br>
        Kalender lunar; kalender solar; kalender Hijriah; konversi kalender; siklus Bulan; dan dasar penentuan awal bulan Hijriah.
      </td>
      <td style="text-align:center;">PDF</td>
      <td style="text-align:center;">
        <a href="/files/teaching/ilmu-falak/05-Dasar%20Penentuan%20Awal%20Bulan%20Hijriyah.pdf"
           target="_blank"
           rel="noopener noreferrer">
          <strong>Download PDF</strong>
        </a>
      </td>
    </tr>

    <tr>
      <td style="text-align:center;">10</td>
      <td>
        <strong>Hisab Awal Bulan Hijriah</strong><br>
        Ijtimak; elongasi; tinggi hilal; umur Bulan; azimut; metode hisab hakiki; dan metode hisab kontemporer.
      </td>
      <td style="text-align:center;">PPT / PDF</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">11</td>
      <td>
        <strong>Rukyat Hilal dan Kriteria Visibilitas</strong><br>
        Konsep rukyat; faktor atmosfer; kontras hilal; kriteria MABIMS; keunggulan dan kelemahan kriteria kalender MABIMS; model visibilitas hilal; dan laporan observasi.
      </td>
      <td style="text-align:center;">PDF</td>
      <td style="text-align:center;">
        <a href="/files/teaching/ilmu-falak/07-Keunggulan%20dan%20Kelemahan%20Kalender%20MABIMS.pdf"
           target="_blank"
           rel="noopener noreferrer">
          <strong>Download PDF</strong>
        </a>
      </td>
    </tr>

    <tr>
      <td style="text-align:center;">12</td>
      <td>
        <strong>Praktik Observasi Hilal dan Dokumentasi</strong><br>
        Persiapan observasi; pemilihan lokasi; instrumen; teleskop; kamera digital; dokumentasi; dan pencatatan hasil rukyat.
      </td>
      <td style="text-align:center;">Practicum</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">13</td>
      <td>
        <strong>Gerhana Matahari dan Gerhana Bulan</strong><br>
        Mekanisme gerhana; jenis gerhana; perhitungan dasar; observasi; aspek fikih; dan pelaksanaan salat gerhana.
      </td>
      <td style="text-align:center;">PPT / PDF</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">14</td>
      <td>
        <strong>Instrumen Astronomi dan Digital Imaging</strong><br>
        Teleskop; kamera; sensor; CCD/CMOS; aplikasi astronomi; fotografi hilal; pengolahan citra; dan dokumentasi astronomis.
      </td>
      <td style="text-align:center;">PPT / PDF</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

    <tr>
      <td style="text-align:center;">15</td>
      <td>
        <strong>Integrasi Hisab, Rukyat, dan Hukum Islam</strong><br>
        Hubungan bukti astronomis dan penalaran fikih; otoritas penetapan awal bulan; problem unifikasi kalender Hijriah; serta isu kontemporer hisab-rukyat.
      </td>
      <td style="text-align:center;">PDF</td>
      <td style="text-align:center;">
        <a href="/files/teaching/ilmu-falak/06-Problema%20Unifikasi%20Kalender%20Hijriyah.pdf"
           target="_blank"
           rel="noopener noreferrer">
          <strong>Download PDF</strong>
        </a>
      </td>
    </tr>

    <tr>
      <td style="text-align:center;">16</td>
      <td>
        <strong>Ujian Akhir Semester (UAS)</strong><br>
        Evaluasi komprehensif atau presentasi proyek akhir terkait aplikasi Ilmu Falak.
      </td>
      <td style="text-align:center;">Final Assessment</td>
      <td style="text-align:center;"><em>Coming soon</em></td>
    </tr>

  </tbody>

</table>

</div>


## Learning Approach

The course combines conceptual study, astronomical calculation, field practice, observation, and digital tools. Learning activities include:

- Lectures and guided discussion
- Astronomical calculation exercises
- Qibla direction practicum
- Prayer-time calculation and verification
- Crescent observation and documentation
- Use of astronomical instruments and digital applications
- Analysis of contemporary *hisab–rukyat* issues
- Integration of astronomical evidence with Islamic legal reasoning


## Assessment

Assessment may include:

- Class participation and discussion
- Astronomical calculation assignments
- Practicum and fieldwork
- Observation reports
- Mid-Semester Examination (UTS)
- Individual or group projects
- Final Examination (UAS) or final project presentation


## Learning Resources

- <strong>RPS / Course Syllabus</strong> —
  <a href="/files/teaching/ilmu-falak/RPS_OBE_100_TEMPLATE_Ilmu_Falak.pdf"
     target="_blank"
     rel="noopener noreferrer">
    Download PDF
  </a>

- **Practicum Guide** — Coming soon
- **Astronomical Calculation Worksheets** — Coming soon
- **Observation and Fieldwork Forms** — Coming soon
- **Assignment and Assessment Rubrics** — Coming soon
- **Reading List and References** — Coming soon
- **Astronomical Software and Digital Tools** — Coming soon


## Lecture Gallery

<div class="falak-gallery" id="falakGallery">

  <div class="falak-gallery-window">

    <div class="falak-gallery-track" id="falakGalleryTrack">

      <!-- PHOTO 01 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-01.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-01.jpeg"
            alt="Ilmu Falak Lecture 1">
        </a>
      </div>


      <!-- PHOTO 02 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-02.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-02.jpeg"
            alt="Ilmu Falak Lecture 2">
        </a>
      </div>


      <!-- PHOTO 03 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-03.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-03.jpeg"
            alt="Ilmu Falak Lecture 3">
        </a>
      </div>


      <!-- PHOTO 04 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-04.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-04.jpeg"
            alt="Ilmu Falak Lecture 4">
        </a>
      </div>


      <!-- PHOTO 05 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-05.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-05.jpeg"
            alt="Ilmu Falak Lecture 5">
        </a>
      </div>


      <!-- PHOTO 06 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-06.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-06.jpeg"
            alt="Ilmu Falak Lecture 6">
        </a>
      </div>


      <!-- PHOTO 07 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-07.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-07.jpeg"
            alt="Ilmu Falak Lecture 7">
        </a>
      </div>


      <!-- PHOTO 08 -->

      <div class="falak-gallery-slide">
        <a href="/images/teaching/ilmu-falak/Kuliah-08.jpeg">
          <img
            src="/images/teaching/ilmu-falak/Kuliah-08.jpeg"
            alt="Ilmu Falak Lecture 8">
        </a>
      </div>

    </div>

  </div>


  <!-- PREVIOUS PHOTO BUTTON -->

  <button
    type="button"
    class="falak-gallery-arrow falak-gallery-prev"
    id="falakGalleryPrev"
    aria-label="Previous photograph">
    &#10094;
  </button>


  <!-- NEXT PHOTO BUTTON -->

  <button
    type="button"
    class="falak-gallery-arrow falak-gallery-next"
    id="falakGalleryNext"
    aria-label="Next photograph">
    &#10095;
  </button>

</div>


<!-- GALLERY CONTROLS -->

<div class="falak-gallery-controls">

  <div
    class="falak-gallery-dots"
    id="falakGalleryDots">
  </div>

  <button
    type="button"
    class="falak-gallery-pause"
    id="falakGalleryPause">
    &#10074;&#10074; Pause
  </button>

</div>


<!-- GALLERY CAPTION -->

<p class="falak-gallery-caption">
  Classroom activities and learning experiences in Islamic Astronomy.
  Click any photograph to enlarge.
</p>


<!-- =====================================================
     FULLSCREEN LIGHTBOX
===================================================== -->

<div
  class="falak-lightbox"
  id="falakLightbox"
  role="dialog"
  aria-modal="true"
  aria-label="Lecture photograph"
  hidden>

  <button
    type="button"
    class="falak-lightbox-close"
    id="falakLightboxClose"
    aria-label="Close photograph">
    &times;
  </button>

  <button
    type="button"
    class="falak-lightbox-arrow falak-lightbox-prev"
    id="falakLightboxPrev"
    aria-label="Previous photograph">
    &#10094;
  </button>

  <img
    id="falakLightboxImage"
    alt="Enlarged lecture photograph">

  <button
    type="button"
    class="falak-lightbox-arrow falak-lightbox-next"
    id="falakLightboxNext"
    aria-label="Next photograph">
    &#10095;
  </button>

  <div
    class="falak-lightbox-counter"
    id="falakLightboxCounter">
  </div>

</div>


<!-- =====================================================
     AUTOMATIC GALLERY JAVASCRIPT
===================================================== -->

<script>

(function () {

  const gallery = document.getElementById('falakGallery');

  const track = document.getElementById('falakGalleryTrack');

  const dotsContainer = document.getElementById('falakGalleryDots');

  const prevButton = document.getElementById('falakGalleryPrev');

  const nextButton = document.getElementById('falakGalleryNext');

  const pauseButton = document.getElementById('falakGalleryPause');

  const lightbox = document.getElementById('falakLightbox');

  const lightboxImage = document.getElementById('falakLightboxImage');

  const lightboxCounter = document.getElementById('falakLightboxCounter');

  const lightboxClose = document.getElementById('falakLightboxClose');

  const lightboxPrev = document.getElementById('falakLightboxPrev');

  const lightboxNext = document.getElementById('falakLightboxNext');


  if (!gallery || !track) {
    return;
  }


  const slides = Array.from(
    track.querySelectorAll('.falak-gallery-slide')
  );

  if (slides.length === 0) {
    return;
  }

  const totalPhotos = slides.length;

  const photos = slides.map(function(slide) {

    const image = slide.querySelector('img');

    return {
      src: image.getAttribute('src'),
      alt: image.getAttribute('alt')
    };

  });


  /* ===================================================
     SETTINGS
  =================================================== */

  const slideInterval = 4000;

  let currentIndex = 0;

  let lightboxIndex = 0;

  let timer = null;

  let isHovered = false;

  let isFocused = false;

  let isPaused = window.matchMedia(
    '(prefers-reduced-motion: reduce)'
  ).matches;

  let previousOverflow = '';

  let previousFocus = null;


  /* ===================================================
     RESPONSIVE NUMBER OF PHOTOS
  =================================================== */

  function visiblePhotos() {

    if (window.innerWidth <= 480) {
      return 1;
    }

    if (window.innerWidth <= 768) {
      return 2;
    }

    return 3;

  }


  function maximumIndex() {

    return Math.max(
      0,
      totalPhotos - visiblePhotos()
    );

  }


  /* ===================================================
     UPDATE GALLERY POSITION
  =================================================== */

  function updateGallery() {

    const gap = parseFloat(
      getComputedStyle(track).columnGap
    ) || 15;

    const slideWidth =
      slides[0].getBoundingClientRect().width;

    const movement =
      currentIndex * (slideWidth + gap);

    track.style.transform =
      'translateX(-' + movement + 'px)';


    slides.forEach(function(slide, index) {

      const visible =
        index >= currentIndex &&
        index < currentIndex + visiblePhotos();

      slide.setAttribute(
        'aria-hidden',
        String(!visible)
      );

      slide.querySelector('a').tabIndex =
        visible ? 0 : -1;

    });


    const dots = dotsContainer.querySelectorAll(
      '.falak-gallery-dot'
    );

    dots.forEach(function(dot, index) {

      dot.classList.toggle(
        'active',
        index === currentIndex
      );

      dot.setAttribute(
        'aria-current',
        index === currentIndex ? 'true' : 'false'
      );

    });

  }


  /* ===================================================
     CREATE NAVIGATION DOTS
  =================================================== */

  function createDots() {

    dotsContainer.innerHTML = '';

    for (let i = 0; i <= maximumIndex(); i++) {

      const dot = document.createElement('button');

      dot.type = 'button';

      dot.className = 'falak-gallery-dot';

      dot.setAttribute(
        'aria-label',
        'Gallery position ' + (i + 1)
      );

      dot.addEventListener('click', function() {

        currentIndex = i;

        updateGallery();

        startAutoSlide();

      });

      dotsContainer.appendChild(dot);

    }

  }


  /* ===================================================
     NEXT AND PREVIOUS PHOTO
  =================================================== */

  function nextPhoto() {

    if (currentIndex >= maximumIndex()) {

      currentIndex = 0;

    } else {

      currentIndex++;

    }

    updateGallery();

  }


  function previousPhoto() {

    if (currentIndex <= 0) {

      currentIndex = maximumIndex();

    } else {

      currentIndex--;

    }

    updateGallery();

  }


  /* ===================================================
     AUTOMATIC SLIDESHOW
  =================================================== */

  function stopAutoSlide() {

    if (timer !== null) {

      clearInterval(timer);

      timer = null;

    }

  }


  function startAutoSlide() {

    stopAutoSlide();

    if (
      !isPaused &&
      !isHovered &&
      !isFocused &&
      lightbox.hidden &&
      !document.hidden &&
      maximumIndex() > 0
    ) {

      timer = setInterval(
        nextPhoto,
        slideInterval
      );

    }

  }


  /* ===================================================
     GALLERY BUTTON EVENTS
  =================================================== */

  prevButton.addEventListener('click', function() {

    previousPhoto();

    startAutoSlide();

  });


  nextButton.addEventListener('click', function() {

    nextPhoto();

    startAutoSlide();

  });


  gallery.addEventListener('mouseenter', function() {

    isHovered = true;

    stopAutoSlide();

  });


  gallery.addEventListener('mouseleave', function() {

    isHovered = false;

    startAutoSlide();

  });


  gallery.addEventListener('focusin', function() {

    isFocused = true;

    stopAutoSlide();

  });


  gallery.addEventListener('focusout', function(event) {

    if (!gallery.contains(event.relatedTarget)) {

      isFocused = false;

      startAutoSlide();

    }

  });


  /* ===================================================
     PAUSE AND PLAY BUTTON
  =================================================== */

  function updatePauseButton() {

    if (isPaused) {

      pauseButton.innerHTML = '&#9654; Play';

    } else {

      pauseButton.innerHTML =
        '&#10074;&#10074; Pause';

    }

  }


  pauseButton.addEventListener('click', function() {

    isPaused = !isPaused;

    updatePauseButton();

    startAutoSlide();

  });


  /* ===================================================
     FULLSCREEN LIGHTBOX
  =================================================== */

  function updateLightbox() {

    lightboxImage.src =
      photos[lightboxIndex].src;

    lightboxImage.alt =
      photos[lightboxIndex].alt;

    lightboxCounter.textContent =
      (lightboxIndex + 1) + ' / ' + totalPhotos;

  }


  function openLightbox(index) {

    lightboxIndex = index;

    previousFocus = document.activeElement;

    previousOverflow =
      document.body.style.overflow;

    updateLightbox();

    lightbox.hidden = false;

    document.body.style.overflow = 'hidden';

    stopAutoSlide();

    lightboxClose.focus();

  }


  function closeLightbox() {

    lightbox.hidden = true;

    document.body.style.overflow =
      previousOverflow;

    if (previousFocus) {

      previousFocus.focus();

    }

    startAutoSlide();

  }


  function nextLightboxPhoto() {

    lightboxIndex =
      (lightboxIndex + 1) % totalPhotos;

    updateLightbox();

  }


  function previousLightboxPhoto() {

    lightboxIndex =
      (lightboxIndex - 1 + totalPhotos) %
      totalPhotos;

    updateLightbox();

  }


  /* ===================================================
     CLICK PHOTO TO ENLARGE
  =================================================== */

  slides.forEach(function(slide, index) {

    const link = slide.querySelector('a');

    link.addEventListener('click', function(event) {

      event.preventDefault();

      openLightbox(index);

    });

  });


  lightboxClose.addEventListener(
    'click',
    closeLightbox
  );


  lightboxNext.addEventListener(
    'click',
    nextLightboxPhoto
  );


  lightboxPrev.addEventListener(
    'click',
    previousLightboxPhoto
  );


  lightbox.addEventListener('click', function(event) {

    if (event.target === lightbox) {

      closeLightbox();

    }

  });


  /* ===================================================
     KEYBOARD NAVIGATION
  =================================================== */

  document.addEventListener('keydown', function(event) {

    if (lightbox.hidden) {

      return;

    }


    if (event.key === 'Escape') {

      closeLightbox();

    }


    if (event.key === 'ArrowRight') {

      event.preventDefault();

      nextLightboxPhoto();

    }


    if (event.key === 'ArrowLeft') {

      event.preventDefault();

      previousLightboxPhoto();

    }


    if (event.key === 'Tab') {

      const controls = [
        lightboxClose,
        lightboxPrev,
        lightboxNext
      ];

      const first = controls[0];

      const last = controls[controls.length - 1];

      if (
        event.shiftKey &&
        document.activeElement === first
      ) {

        event.preventDefault();

        last.focus();

      } else if (
        !event.shiftKey &&
        document.activeElement === last
      ) {

        event.preventDefault();

        first.focus();

      }

    }

  });


  /* ===================================================
     RESPONSIVE WINDOW RESIZE
  =================================================== */

  window.addEventListener('resize', function() {

    currentIndex = Math.min(
      currentIndex,
      maximumIndex()
    );

    createDots();

    updateGallery();

    startAutoSlide();

  });


  /* ===================================================
     PAUSE WHEN BROWSER TAB IS INACTIVE
  =================================================== */

  document.addEventListener(
    'visibilitychange',
    function() {

      if (document.hidden) {

        stopAutoSlide();

      } else {

        startAutoSlide();

      }

    }
  );


  /* ===================================================
     INITIALISE GALLERY
  =================================================== */

  createDots();

  updateGallery();

  updatePauseButton();

  startAutoSlide();

})();

</script>


{% include teaching-navigation.html position="bottom" %}
