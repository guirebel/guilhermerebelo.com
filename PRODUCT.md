# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary:** people who commission architecture and interiors photography: architecture studios, interior designers, builders and developers, plus editorial outlets, agencies and brands. They are judging whether Guilherme can photograph their building or space, and then getting in touch.
- **Secondary (retouch page only):** agencies and photographers who might hire Guilherme as a retoucher. They see `/retouch/` only through a link he sends them directly.

## Product Purpose

guilhermerebelo.com is Guilherme Rebelo's portfolio as an architecture photographer based in Lisbon and São Paulo. It shows finished commissions, project by project, so a prospective client can judge the work and write to him. Success is a commission enquiry by email (estudio@guilhermerebelo.com) or phone (+351 912 202 000).

## Positioning

- An architect photographing architecture: he graduated in Architecture in 2008 and photographs buildings "com o olhar de arquiteto".
- He works with natural light only: "Fotografia de arquitetura, feita com luz natural."
- He works between Lisbon and São Paulo, with a body of work in Berlin, Stuttgart, Valencia, Mexico City and Minas Gerais, and takes commissions anywhere.

## Operating Context

- The main site is in European Portuguese (`pt-PT`). The retouch page is in English.
- Pages: home (`index.html`) with every project in sequence and a random cover image; `sobre.html` (about, with portrait); a contact footer on every page. `projetos.html` and `publicacoes.html` are stubs.
- Each project lists its name, architects and location. Year information was removed on purpose.
- Clicking a photograph opens it large. Instagram (`guilhermerebelo.foto`) opens in a new tab.
- `/retouch/` is a hidden, `noindex` before/after portfolio (automotive campaigns, architecture and interiors) used as a private pitch link. It stays separate from the main site and its navigation.

## Capabilities and Constraints

- Static HTML/CSS with small inline scripts, served from GitHub Pages on the custom domain `guilhermerebelo.com`. No build step.
- SEO is in place and must be kept: titles, meta descriptions, Open Graph tags, `ProfessionalService` JSON-LD, sitemap and robots.
- Projects can be hidden by commenting them out (the CAM — Centro de Arte Moderna Gulbenkian project is currently hidden). Hidden projects stay hidden unless Guilherme says otherwise.
- Images live in `images/`. Retouch pairs live in `retouch/img/` as `name.jpg` (after) and `name_B4.jpg` (before).

## Brand Commitments

- The wordmark is lowercase "guilherme rebelo" with a dotless ı. The logo graphic was removed on purpose ("No logo").
- The voice is plain, first person, brief and factual, as in the Sobre text. Natural light and the architect's eye are the core claims.

## Evidence on Hand

- Projects, with their credited architects, which are real and can be cited: Residência pw6, Holzhut, Eisberg and Korkenzieherhaus (rundzwei Architekten); Haus Lademann and Haus Lademann Attic (Christmann Berlin); Palau de les Arts Reina Sofía (Santiago Calatrava); Habitat Zero and Agência Ana Couto (PAX.ARQ); Neue Nationalgalerie (Mies van der Rohe · David Chipperfield Architects renovation); Museo Jumex (David Chipperfield Architects); Barport (Wirth Architekten); CAM Gulbenkian (Kengo Kuma, hidden).
- Press, confirmed real by Guilherme: The New York Times, Dezeen, Designboom and ArchDaily. The "Publicado em" block is currently commented out and can be shown.
- Portrait and Sobre text in `sobre.html`; retouch before/after pairs in `retouch/img/`.
- There are no testimonials, client logos or pricing. Do not invent any.

## Product Principles

1. The photographs are the product. Everything else gives way to them.
2. Credit the architecture: every project names its architects and location.
3. Say only what is true and short, in Guilherme's own plain voice.
4. Make it easy to commission: contact details are always one glance away.
5. Keep the retouch pitch apart from the architecture portfolio.
