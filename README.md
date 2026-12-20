# Anatomistvitalis Academic Resource Center

An international, responsive educational platform with a branded welcome screen, subject-specific learning hubs and an independently organised lesson library for anatomy, physiology, pathophysiology, pathology, rehabilitation and biomedical sciences. The current curriculum contains 130 topic articles, 94 topic-based question-bank items, original schematic diagrams, a dedicated memory-aid library, topic pages with shareable URLs, local lesson completion tracking, and a Progressive Web App (PWA) manifest with offline caching.

## Publish with GitHub Pages

This repository includes a GitHub Actions workflow that deploys the static website after pushes to `main`.

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** as the source.
3. Open the **Actions** tab and check the deployment workflow.
4. Once the workflow succeeds, the site should be available at:

   https://olaraphael.github.io/Anatomistvitalis_Academic_Resource_center/

If the workflow reports that the Pages site was not found, return to **Settings → Pages**, confirm **GitHub Actions** is selected, save the setting, and rerun the workflow from the **Actions** tab.

## Learning content and visual aids

- Neuroanatomy now progresses from foundational organisation to sensory and motor pathways, brainstem nuclei, cerebellum, basal ganglia, limbic circuits, CSF flow, spinal cord localisation and stroke anatomy.
- Embryology progresses from history and developmental principles through gametogenesis, weeks 1–4, organogenesis, fetal circulation, placenta and teratology.
- The repository contains at least 154 HTML pages after the addition of four standalone head and neck articles. The XML sitemap currently contains 155 URL entries, including the welcome page, subject-selection dashboard, preserved lesson library, subject hubs, regional anatomy curriculum, question bank, visual resources and individual topic pages. The question bank currently contains 94 entries: 70 multiple-choice questions and 24 short-answer questions. See `CONTENT_AUDIT.md` for the article inventory and the distinction between structural triage and detailed expert review.
- Original diagrams are stored as SVG files in `diagrams/`. Mnemonics and retrieval cues are available in lesson modals and at `memory-aids/`.
- The root welcome page presents the Anatomistvitalis name treatment, an install control and a continue link. The founder biography and public social/support links are available on a dedicated About page and directly from the subject dashboard. No Gmail sign-in or student account is required. The subject dashboard separates Anatomy, Physiology, Pathology and Pathophysiology, Physiotherapy, Biomedical Sciences and Research Methodology into their own hubs. The previous long homepage has been preserved as `library.html`. The app manifest includes 192px and 512px PNG icons as well as SVG fallbacks. The service worker caches core files and selected new lessons, and caches other visited pages as they are opened. Installation availability still depends on browser/device support and must be tested on the target device.
- Google Analytics 4 is configured with Measurement ID `G-MS73LHJC9D`. Verify collection in the GA4 Realtime report and apply any privacy or consent requirements relevant to your audience.

## Hosting elsewhere

The site is a static HTML/CSS/JavaScript project and can be copied to another static host. Upload the complete repository output—including `index.html`, `topics/`, `diagrams/`, `icons/`, `memory-aids/`, `manifest.webmanifest`, `service-worker.js`, `sitemap.xml` and `robots.txt`—and serve it over HTTPS. If the public base URL changes, update canonical URLs, Open Graph URLs, sitemap URLs, robots.txt and any absolute links. For a custom domain while staying on GitHub Pages, configure the domain in repository **Settings → Pages** and add the required DNS records.

## Current release limitations

- This is a static front-end release; it does not yet have server-backed student accounts, cross-device synchronisation, an administrator dashboard or a persistent database.
- Lesson completion is saved only in the learner's current browser on the current device.
- The lessons and quiz are starter educational content and should be expanded and reviewed by qualified subject experts before being presented as a comprehensive medical curriculum.
- Educational content is not personal medical advice.
