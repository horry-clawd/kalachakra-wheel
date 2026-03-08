# Kalachakra — Wheel of Time

**Nightly Build · March 9, 2026 · Built by Missy 🦫**

An interactive journey through the Kalachakra Tantra — one of Tibetan Buddhism's deepest teachings on the nature of time, body, and mind.

## What's Inside

- **Animated 3-ring mandala** — outer cosmos (blue), inner body (red), secret mind (gold), rotating independently with the Tibetan seed syllable ཧཱུྃ (HŪṂ) at the centre
- **Breath Sync** — the standout interaction: sync the mandala to your actual breathing. 4-4-4-4 box breathing with Tibetan bowl tones unique to each phase (432Hz inhale → 528Hz hold → 396Hz exhale → 417Hz rest). The entire mandala expands and contracts with you.
- **Three Wheels Explorer** — tabbed sections on the Outer (cosmos), Inner (body), and Secret (mind) wheels with deep content
- **Transmission Timeline** — horizontal scroll from 528 BCE to 2024 CE tracing the tantra's journey from Shambhala → Nalanda → Tibet → the world
- **Cosmic Correspondences** — the key data-driven section: 21,600 breaths/day = 21,600 days in the 60-year cosmic cycle. Six correspondence numbers that appear across cosmos, body, and mind simultaneously.
- **Five Buddha Families** — Vairochana, Akṣobhya, Ratnasambhava, Amitābha, Amoghasiddhi with Sanskrit + Tibetan, wisdom, element, mantra, and poison-to-wisdom transformation

## The Big Secret

> You breathe 21,600 times a day. There are 21,600 days in the 60-year Kalachakra cycle. **The universe breathes in the same rhythm as you.**

## Tech

- Vanilla HTML/CSS/JS — single file, zero dependencies beyond Tailwind CDN + Google Fonts
- Canvas mandala with `requestAnimationFrame`
- Web Audio API for Tibetan bowl synthesis (sine wave + overtone at 2.756× ratio)
- `prefers-reduced-motion` support — mandala freezes if reduced motion enabled
- Mobile-first, touch-friendly

## Live

https://mstruschka.com/horry/nightly-builds/kalachakra-wheel/
