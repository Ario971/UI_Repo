---
title: "Show HN: Picture as a QR Code – Visual QR Code Generator (Image Fills the Code)"
source: "Hacker News Top + Show HN"
url: "https://pictureqrcode.com/"
date: "2026-12-06"
topic: "AI agents"
type: "article"
read: false
summary: "Hi HN, normal QR code generators only put a small image in the center of the code. I built a QR Generator that adds any picture the size of the whole code. About a year ago, I saw some halftone QR codes which people drew manually (Later I figured out that people did this already back in 2013). I thought, this could also be done automatically and started t... (Local summary fallback used.)"
---

Hi HN, normal QR code generators only put a small image in the center of the code. I built a QR Generator that adds any picture the size of the whole code. About a year ago, I saw some halftone QR codes which people drew manually (Later I figured out that people did this already back in 2013). I thought, this could also be done automatically and started to build this QR code generator. I think the generated codes look awesome. But people pointed out that now the codes look stylish, but they do not look like QR codes anymore and so people wouldn't know to scan them. This led me to the version I have today, a combination of a normal QR code together with the halftone QR code. I generate different layers, the base layer is a default QR code. Then comes the user's picture full size. On top of these, I add a faded layer of a normal QR code (for the user to recognise it's a QR code) and the small dots from the halftone QR code (for the scanner to read). Then I stitch all the layers together and that's the final image. There are AI QR code generators, but this is something else. With AI, your logo or picture will get lost in AI shenanigans. While with my generator, your image stays there. And now for the legal part, the free version adds a small attribution in the lower right corner. And I upload your picture to my server, so I can optimise the QR code (for example removing the "dots" of the code where your face is in the image). The codes are static by default and so will never expire. What do you guys think? And if you are more curious about the technical details, or anything else, I'm happy to answer any questions!
