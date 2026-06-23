# Design QA

final result: passed

Viewport tested: 390 x 844 mobile.

Checks:
- No horizontal scrolling: `scrollWidth` equals `clientWidth` at 390px.
- All local image assets load successfully.
- Scroll-triggered sections reveal as the page is scrolled.
- 3D variety card flip interaction works.
- WeChat contact panel opens from the bottom CTA.
- CSS transition and animation durations are kept at or below 800ms.

Notes:
- The map link uses a placeholder AMap coordinate and should be replaced with the real orchard address before launch.
- The phone link uses a placeholder number and should be replaced with the real sales phone number.
