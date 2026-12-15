# FrameNest Studio

**A browser-based photo recap video maker inspired by the screen-hop visual style.**

FrameNest Studio is a web-based application that transforms a collection of photographs into a personalised recap video. It brings together photo arrangement, custom placement controls, animation effects, live previews, and video export in one accessible interface.

The project is inspired by the screen-hop concept, where photographs appear nested within the surfaces of subsequent photographs, creating a continuous visual pull-back effect.

## Features

### Photo Management
- Upload multiple photographs.
- Arrange and customise individual photo placements.
- Fine-tune photo positioning within the editor.

### Photo Editing
- **Move:** Reposition photographs without changing their proportions.
- **Stretch:** Adjust individual corners freely to change photo dimensions.
- **Resize:** Scale photographs while maintaining their original proportions.
- Reset individual photo placements.

### Video Customisation
- Multiple aspect ratios: horizontal, vertical, and square.
- Smooth and stop-motion animation styles.
- Flash, soft, and natural visual treatments.
- Adjustable video duration.
- Customised opening and ending sequences.

### Preview and Export
- Preview the composition before exporting.
- Generate personalised recap videos directly in the browser.
- Export and save the completed video.

## Technology Stack

- HTML5
- CSS3
- JavaScript
- HTML Canvas API
- MediaRecorder API
- MP4 Muxer

## How to Use

1. Open FrameNest Studio in a supported web browser.
2. Upload the photographs you want to include.
3. Arrange and fine-tune their positions.
4. Select your preferred video aspect ratio.
5. Choose an animation style and visual treatment.
6. Adjust the video duration.
7. Preview the result.
8. Generate and save your video.

## Privacy

FrameNest Studio is designed to process selected photographs directly within the browser.

- Photographs are processed locally by the application.
- The application does not intentionally upload selected photographs or generated videos to an app server.
- Temporary browser object URLs are used during editing and preview.
- External resources, including Google Fonts and the MP4 Muxer library hosted through jsDelivr, are loaded to support the application.

Third-party resource providers and the website hosting provider may process standard connection information, such as IP addresses and browser request details.

Users should avoid uploading sensitive or confidential photographs unless they are comfortable with the relevant privacy practices.

## Inspiration and Acknowledgements

FrameNest Studio draws creative inspiration from the screen-hop concept documented in:

**[Keeran.ai – GitHub Repository](https://github.com/kjagsadvisors/keeran.ai)** by Keeran Jagadesan.

The repository's documentation, including `SKILL.md`, `README.md`, `TASTE.md`, and its example specification, informed the project's visual direction and creative approach.

The inspiration includes:
- Photographs nested within the surfaces of subsequent photographs.
- A stop-motion pull-back visual effect.
- Flash and light visual treatments.
- Opening and ending sequence concepts.

The website's implementation was written independently. No source code from `screenhop.py` was used or copied.

The website's user experience was also informed by [Edit Its Kiosk](https://edit-itskiosk.com/), which served as a reference for the overall photo recap workflow.

FrameNest Studio is an independent browser-based implementation inspired by these creative references. It is not affiliated with or endorsed by the original project's author.

## Deployment

FrameNest Studio can be hosted using GitHub Pages.

1. Create a GitHub repository.
2. Upload the application file as `index.html`.
3. Open the repository's **Settings → Pages** section.
4. Select the deployment branch and folder.
5. Save the configuration.
6. Access the published website through the generated GitHub Pages URL.

## Project Purpose

This project explores browser-based creative tools and demonstrates how HTML, CSS, and JavaScript can be used to build an interactive photo editing and video-generation experience without requiring dedicated desktop video-editing software.

## License

The FrameNest Studio implementation is an independent project. No open-source licence has currently been specified for this project's own source code.

The Keeran.ai repository retains its original MIT licence. No code from that repository was incorporated into this implementation, according to the project's development history.

---

**FrameNest Studio**

*Create. Arrange. Relive.*
