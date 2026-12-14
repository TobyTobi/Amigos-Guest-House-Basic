# Amigos Guest House demo notes

## Design plan
Quality line: a calm, trusted place to sleep. The page must feel like a quiet hotel desk and work with one hand on a phone.

- Palette: slate ground #1B2B3B, deep bar #0E1721, pale cool grey #F1F4F8, surface #E1E8EF. One accent: teal #7CCFD3 on dark and the same teal in deep form #0B6470 on light.
- Fonts: Newsreader (display) and Albert Sans (body). Neither is on the banned list.
- Layout: dark hero with a large room key tag drawn in SVG (the memorable thing, it carries the address). Pale rooms section with sample floor plans of different sizes. Dark "what is included" section with a staggered two-column list. Pale location section with a sketch map. Dark contact section. Slim footer.
- Check: this is not the template layout. No centred hero, no three equal icon cards, no logo row, no testimonials.
- Highlight idea: one italic underlined word ("sleep") with a teal underline.

## Facts used
- Name: Amigos Guest House (also listed as Amigos Hotel).
- Address: 16 Fadeyi Street, Agbowo UI, off Akintoba Street, behind Doctors Polyclinic, Ibadan. Near the University of Ibadan gate area.
- Phone and WhatsApp: 0806 666 8666.
- Facebook page link.
- Listed on Booking.com (no link used, none supplied).
- From third-party listings, owner must confirm: 24-hour front desk, room service, air conditioning, a desk in rooms, parking, family rooms.

## Sample items the owner must replace
- Section "Sample rooms": the three room types (Family room, Double room, Single room), their floor plans, bed layouts and descriptions.
- No prices exist on the page. Add real rates only when the owner gives them.
- The key tag SVG in the hero (replace with real photos when available).
- Sketch map in the location section: shapes and positions are indicative only. Replace with a real map or photo.
- The four directions steps: owner must check them.
- The line "A call or message here books direct" and the Booking.com line.
- Descriptions in "What is included" (short sentences added to each listed item).
- Demo bar at the top of both pages: remove at launch.
- Unknown and not used: room names, rates, photos, check-in times, reviews, email, room count.

## Colour tokens and contrast (computed with a script)
| Pair | Ratio | Need |
|---|---|---|
| Demo bar text #C5D2DF on #0E1721 | 11.74 | 4.5 |
| Text #EAF0F6 on #1B2B3B | 12.57 | 4.5 |
| Muted #B4C3D2 on #1B2B3B | 8.02 | 4.5 |
| Text #EAF0F6 on hover surface #263A4E | 10.18 | 4.5 |
| Button text #0F1A24 on #7CCFD3 | 9.82 | 4.5 |
| Button hover #0F1A24 on #A2DEE1 | 11.79 | 4.5 |
| Button pressed #0F1A24 on #5FBFC4 | 8.16 | 4.5 |
| Quiet button border #B4C3D2 on #1B2B3B | 8.02 | 3 |
| Quiet button pressed text on #1F3043 | 11.71 | 4.5 |
| Accent #7CCFD3 on #1B2B3B (focus, underline) | 8.06 | 3 |
| Text #15202B on #F1F4F8 | 14.95 | 4.5 |
| Muted #44566A on #F1F4F8 | 6.84 | 4.5 |
| Muted #44566A on #E1E8EF | 6.10 | 4.5 |
| Text #15202B on #E1E8EF | 13.34 | 4.5 |
| Link #0B6470 on #F1F4F8 | 6.20 | 4.5 |
| Accent-deep #0B6470 on #E1E8EF | 5.53 | 3 |
| Focus ring #0B6470 on #F1F4F8 | 6.20 | 3 |
| Footer text #C5D2DF on #0E1721 | 11.74 | 4.5 |
| Focus ring #7CCFD3 on #0E1721 | 10.08 | 3 |
| Key tag ink #0F1A24 on #EAF0F6 | 15.33 | 4.5 |
| Key tag muted ink #3A4B5D on #EAF0F6 | 7.80 | 4.5 |
| Map text on building | 14.95 | 4.5 |
| Map text on Amigos block | 12.57 | 4.5 |
| Map road #44566A on #E1E8EF | 6.10 | 3 |

Lowest ratio: 5.53 (UI part). Lowest text ratio: 6.10. All pass.

## Font choice
Newsreader gives a calm, printed-letter feel for headings, and Albert Sans stays plain and easy to read at 17px.

## Before launch
- Self-host the fonts before launch.
- Add real photos, real rates and a real map.
- Confirm all items marked "owner must confirm".
- Remove the demo bar.
- Add a social share image, sitemap and local business schema (use the seo-local skill).

## Removed or fixed
- Searched the code for gradients, left borders, hr, uppercase, middots, banned fonts, infinite animations, "transition: all" and "outline: none". Only one hit: the word "gradients" in a CSS comment. Reworded.
- No script.js: the page needs no JavaScript.
- Motion: buttons move 2px in 200ms. Reduced motion removes it.
- All tap targets 44px or more (checked by script). Body text 17px. All SVG have width and height.
- Browser check: the Browser pane was shared with other agents and shrank to 278px wide. At 278px the page had no horizontal scroll and no tap target under 44px, and both fonts loaded. A 1440px view and a visual pass of the lower sections were not done.
