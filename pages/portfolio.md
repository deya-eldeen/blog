---
layout: page
show_hero: true
hero_image: /assets/img/hero/deya-portfolio.webp
hero_image_alt: "A clay-style developer smiling at the camera, surrounded by floating app screens, abstract app tiles, and an idea lightbulb"
title: Portfolio
hide_title: true
permalink: /portfolio/
subtitle: "Apps, libraries, and projects I maintain"
position: 2
tags:
  - Portfolio
  - Apps
  - Libraries
  - iOS
  - Swift
hide_tags: true
---



<div class="portfolio-page">
  <section class="portfolio-section">
    <h2 class="portfolio-section-title">Apps</h2>
    <p class="portfolio-intro">Published iOS apps and developer tools I maintain.</p>

    <article class="portfolio-card portfolio-app-card">
      <div class="portfolio-app-header">
        <img
          class="portfolio-app-icon"
          src="/images/apps/reactive-playground-icon.jpg"
          alt="Reactive Playground app icon"
          loading="lazy"
        >
        <div class="portfolio-app-copy">
          <h3 class="portfolio-app-title">Reactive Playground</h3>
          <p class="portfolio-app-summary">A visual learning app for Rx-style reactive programming.</p>
        </div>
      </div>

      <div class="portfolio-tags">
        <span>Developer Tools</span>
        <span>iPhone and iPad</span>
        <span>iOS 17.0+</span>
        <span>Version 2.0</span>
      </div>

      <div class="portfolio-description">
        <p>
          Reactive Playground helps developers and students understand reactive operators by editing marble timelines directly.
          You can move events, change values, clone or remove items, convert events into errors or completed events, and watch the
          output update live.
        </p>

        <p>The app covers operator categories including:</p>

        <ul>
          <li>Transforming</li>
          <li>Filtering</li>
          <li>Combining</li>
          <li>Error Handling</li>
          <li>Utility</li>
        </ul>

        <p>
          Each playground includes a source timeline, an output timeline, a concise explanation, and a code-style example.
        </p>
      </div>

      <a class="portfolio-link-button" href="https://apps.apple.com/jo/app/reactive-playground/id6784823079?l=ar">View on the App Store</a>
      <p class="portfolio-note">The App Store listing shows that the app does not collect user data.</p>
    </article>

    <article class="portfolio-card portfolio-app-card">
      <div class="portfolio-app-header">
        <img
          class="portfolio-app-icon"
          src="/images/apps/bitwise-playground-icon.jpg"
          alt="Bitwise Playground app icon"
          loading="lazy"
        >
        <div class="portfolio-app-copy">
          <h3 class="portfolio-app-title">Bitwise Playground</h3>
          <p class="portfolio-app-summary">An interactive way to learn bitwise operations.</p>
        </div>
      </div>

      <div class="portfolio-tags">
        <span>Education</span>
        <span>iPhone and iPad</span>
        <span>iOS 17.0+</span>
        <span>Version 1.0</span>
      </div>

      <div class="portfolio-description">
        <p>
          Bitwise Playground makes AND, OR, XOR, NOT, and bit shifts visible. Move a slider and watch every bit flip in
          real time, shown in binary, hex, and decimal at once.
        </p>

        <p>More than 70 interactive lessons are grouped into five tracks:</p>

        <ul>
          <li>Basics</li>
          <li>Practical Uses</li>
          <li>Advanced Uses</li>
          <li>Efficient Bitwise</li>
          <li>Bitwise In Math</li>
        </ul>

        <p>
          Each lesson pairs a hands-on playground with the Swift expression behind it, and progress is tracked per track.
          No ads, no account, and no network access. Everything runs on the device.
        </p>
      </div>

      <a class="portfolio-link-button" href="https://apps.apple.com/hr/app/bitwise-playground/id6787210244">View on the App Store</a>
      <p class="portfolio-note">The App Store listing shows that the app does not collect user data.</p>
    </article>

    <article class="portfolio-card portfolio-app-card">
      <div class="portfolio-app-header">
        <img
          class="portfolio-app-icon"
          src="/images/apps/glb-explorer-icon.svg"
          alt="GLB Explorer app icon"
          loading="lazy"
        >
        <div class="portfolio-app-copy">
          <h3 class="portfolio-app-title">GLB Explorer</h3>
          <p class="portfolio-app-summary">A fast, local-first 3D model inspector that runs in the browser.</p>
        </div>
      </div>

      <div class="portfolio-tags">
        <span>Web App</span>
        <span>Three.js</span>
        <span>3D Tools</span>
        <span>Open Source</span>
      </div>

      <div class="portfolio-description">
        <p>
          GLB Explorer lets you drop in glTF/GLB, FBX, OBJ, STL, USDZ, PLY, or ZIP archives and inspect them from every
          angle with orbit and fly cameras, customizable lighting, and a responsive mobile bottom-sheet layout.
        </p>

        <p>Key inspection tools include:</p>

        <ul>
          <li>Five render modes: textured, solid, wire overlay, solid + wire, and wireframe</li>
          <li>Material studio with specularity, metalness, texture filtering, and a zoomable UV unwrap inspector</li>
          <li>Animation playback with speed control, timeline, camera follow, and in-place root-motion lock</li>
          <li>Lighting presets, exposure, tone mapping, and customizable 3-color gradient skybox</li>
          <li>PNG snapshot export and self-hosted Draco, Meshopt, and KTX2 decoders</li>
        </ul>
      </div>

      <a class="portfolio-link-button" href="https://deya-eldeen.github.io/glb-explorer/">Open GLB Explorer</a>
      <a class="portfolio-link-button" href="https://github.com/deya-eldeen/glb-explorer" style="margin-left: 8px;">View source on GitHub</a>
      <p class="portfolio-note">Everything runs locally in your browser with no uploads, no accounts, and no third-party requests.</p>
    </article>
  </section>

  <section class="portfolio-section">
    <h2 class="portfolio-section-title">Libraries</h2>
    <p class="portfolio-intro">
      A curated list of the most important original frameworks, packages, and reusable libraries from my GitHub profile.
    </p>

    <div class="portfolio-library-grid">
      <article class="portfolio-card portfolio-library-card">
        <img
          class="portfolio-library-image"
          src="/images/libraries/covers/jailbreak_detector.webp"
          alt="A phone with a glowing security shield and magnifying glass inspecting jailbreak indicators"
          width="640" height="400"
          loading="lazy"
        >
        <h3>JailbreakDetector</h3>
        <p>
          A lightweight Swift package for checking common iOS jailbreak indicators through URL-scheme checks,
          suspicious file scans, and write tests. Kept as a legacy security reference.
        </p>
        <div class="portfolio-tags">
          <span>Swift</span>
          <span>iOS</span>
          <span>Security</span>
          <span>SPM</span>
        </div>
        <a class="portfolio-link-button" href="https://github.com/deya-eldeen/JailbreakDetector">Open repository</a>
      </article>

      <article class="portfolio-card portfolio-library-card">
        <img
          class="portfolio-library-image"
          src="/images/libraries/covers/scrambled_keypad.webp"
          alt="A shuffled numeric keypad with glowing keys and arrows indicating randomized digit positions"
          width="640" height="400"
          loading="lazy"
        >
        <h3>ScrambledKeypad</h3>
        <p>
          A dependency-free SwiftUI keypad that randomizes digit positions to reduce smudge-based pattern attacks,
          with optional delete, enter, haptics, and animation support.
        </p>
        <div class="portfolio-tags">
          <span>SwiftUI</span>
          <span>iOS</span>
          <span>Security UX</span>
          <span>SPM</span>
        </div>
        <a class="portfolio-link-button" href="https://github.com/deya-eldeen/ScrambledKeypad">Open repository</a>
      </article>

      <article class="portfolio-card portfolio-library-card">
        <img
          class="portfolio-library-image"
          src="/images/libraries/covers/legacy_swift_crypto.webp"
          alt="A mechanical cipher rotor beside a key and glowing data cube"
          width="640" height="400"
          loading="lazy"
        >
        <h3>LegacySwiftCrypto</h3>
        <p>
          Swift implementations of legacy cryptographic primitives for education and interoperability, including
          older hashes, ciphers, MACs, and password-hash/KDF utilities.
        </p>
        <div class="portfolio-tags">
          <span>Swift</span>
          <span>Cryptography</span>
          <span>Education</span>
          <span>SPM</span>
        </div>
        <a class="portfolio-link-button" href="https://github.com/deya-eldeen/LegacySwiftCrypto">Open repository</a>
      </article>

      <article class="portfolio-card portfolio-library-card">
        <img
          class="portfolio-library-image"
          src="/images/libraries/covers/flat_switch.webp"
          alt="Rounded teal and amber toggle switches showing their on and off states"
          width="640" height="400"
          loading="lazy"
        >
        <h3>FlatSwitch</h3>
        <p>
          A SwiftUI reimagining of the classic FlatSwitch component, with configurable labels, colors, icons,
          sizing, state styling, animation, and accessibility behavior.
        </p>
        <div class="portfolio-tags">
          <span>SwiftUI</span>
          <span>UI Component</span>
          <span>Apple Platforms</span>
          <span>SPM</span>
        </div>
        <a class="portfolio-link-button" href="https://github.com/deya-eldeen/FlatSwitch">Open repository</a>
      </article>

      <article class="portfolio-card portfolio-library-card">
        <img
          class="portfolio-library-image"
          src="/images/libraries/covers/app_curtain.webp"
          alt="A frosted privacy curtain concealing a phone screen beside a padlock"
          width="640" height="400"
          loading="lazy"
        >
        <h3>AppCurtain</h3>
        <p>
          A small iOS privacy helper that displays a blur, solid-color, or custom curtain when an app leaves the
          foreground, then removes it when the app becomes active again.
        </p>
        <div class="portfolio-tags">
          <span>Swift</span>
          <span>iOS</span>
          <span>Privacy</span>
          <span>SPM</span>
        </div>
        <a class="portfolio-link-button" href="https://github.com/deya-eldeen/AppCurtain">Open repository</a>
      </article>

      <article class="portfolio-card portfolio-library-card">
        <img
          class="portfolio-library-image"
          src="/images/libraries/covers/arabic_stopwords.webp"
          alt="A filter separating common Arabic words from meaningful words for text processing"
          width="640" height="400"
          loading="lazy"
        >
        <h3>Arabic Stopwords</h3>
        <p>
          A structured JSON collection of Arabic stopwords grouped for text cleaning, token filtering,
          categorization, search indexing, and machine-learning preprocessing workflows.
        </p>
        <div class="portfolio-tags">
          <span>Arabic NLP</span>
          <span>JSON</span>
          <span>Data Library</span>
          <span>Search</span>
        </div>
        <a class="portfolio-link-button" href="https://github.com/deya-eldeen/arabic_stopwords">Open repository</a>
      </article>
    </div>

    <p class="portfolio-note">
      This section focuses on original repositories rather than forks, demos, and one-off experiments.
    </p>
  </section>

  <section class="portfolio-section">
    <h2 class="portfolio-section-title">Other Projects</h2>
  </section>
</div>

{% include portfolio.html %}
