The Company: Investor Relations Page

1. Submission Summary

	* Tool selection. I identified the tools needed and chose Bootstrap 6 (alpha) loaded from a CDN, so the page runs as plain static HTML with no compiler.
	* Mock-up analysis. I broke the mock-up into seven sections: header/navigation, hero carousel, corporate overview, latest news, CEO video and latest events, filings, and footer. I also noted the colors, fonts, and spacing to reuse as CSS variables.
	* Manual coding, top to bottom. I hand-coded each section in Visual Studio Code in page order: header, carousel, corporate overview, latest news, video embed, latest events, filings, then footer.
	* Mobile-first responsive design. I wrote the base styles for small screens first, then used @media queries and Bootstrap's responsive classes to adapt text, images, and navigation to larger devices. The mock-up has no mobile version, so the responsive decisions are my own (see section 4).
	* Testing and fixes. I checked the page in Chrome DevTools device mode at the sizes listed in section 5, compared it against the mock-up, and fixed alignment and spacing issues.
	* Documentation. I wrote this README.md as a guide to the implementation.

2. Total time spent
 - 1 day.

3. Tools, programs, frameworks, and libraries used



		Tool																		Purpose
		Visual Studio Code											Code editor
		Google Chrome (DevTools device mode)		Preview, debugging, and responsive testing
		Bootstrap 6.0.0-alpha.2 (CDN)						Layout grid, navbar, drawer menu, carousel, form styles
		Bootstrap Icons 1.11.3 (CDN)						Search, chevron, arrow, phone, and envelope icons
		Google Fonts: Lato											Page typography
		Custom CSS (css/style.css)							Section styling, design	 tokens, responsive rules



3. How to Run


Download or clone the project.
Open index.html in a modern browser (double-click it).
An internet connection is needed the first time, because Bootstrap, Bootstrap Icons, and Google Fonts load from CDNs.


4. Project Structure


project/

index.html        # All page markup

css/style.css     # Custom styles and responsive rules

img/              # Hero carousel images

README.md         # This file
