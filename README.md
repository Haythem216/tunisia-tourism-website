# Tunisia — Touristic Destination

## Description

A multi-page responsive website promoting Tunisia as a travel destination. It highlights cities (Hammamet, Mahdia, Tozeur), culture, geography, and practical travel information with media and navigation. I built it for a web fundamentals course final project.

## Technologies Used

- HTML5  
- CSS3  
- JavaScript (vanilla)  
- Hosted on LCSC student web space  

## How to Run / Installation

**Option A — Open locally**

```bash
cd tourismWebsite/FinalProj
python3 -m http.server 8080
```

Open `http://localhost:8080` and use the site navigation.

**Option B — Live demo**

- [Live site on LCSC](https://bonsai.lcsc.edu/hbaccar/CITPT-111/FinalProj/)

## Screenshots or Demo

Add screenshots of the home page, a city page, and the cost page, or rely on the live demo link above.

## What I Learned

- Building a **cohesive multi-page layout** with shared CSS and JS for navigation and popups.  
- Balancing **text, images, and video** without overwhelming load times on static hosting.  
- Practicing **semantic HTML** and responsive patterns for different screen sizes.  

## Future Improvements

- Formalize a mobile navigation pattern (hamburger menu) if the IA grows.  
- Optimize media (compressed images, poster frames for video).  
- Add a simple “contact” or feedback section if the site becomes public-facing long term.  

## Structure

| Path | Description |
|------|-------------|
| `FinalProj/index.html` | Home |
| `FinalProj/hammamet.html`, `mahdia.html`, `tozeur.html` | City pages |
| `FinalProj/cost.html` | Average cost |
| `FinalProj/css/styles.css` | Styles |
| `FinalProj/javaScript/popup&nav.js` | Navigation and popups |
| `FinalProj/media/` | Images, video |
