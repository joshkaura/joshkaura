Most of what I build is about getting software to understand the physical world: a padel ball off the back glass, a weld seam on polished steel, a golfer's hands at the top of the swing. Then I like turning it into something people actually use.

At the moment I'm an AI product engineer at 01Health, building 3D and multimodal AI for a healthtech startup, and a founding engineer at [Vibra](https://www.vibrapadel.shop), where I lead the computer vision. Before that I wrote laser-vision software for welding robots at Cyber-Weld and Oxford Sensors. While I was still at school I spent a summer debugging simulation code at Mercedes-AMG F1. I studied maths at Durham.

### Vibra

<p align="center">
  <img src="assets/vibra/app-profile.jpg" width="24%" alt="A player's Vibra profile with their highlight clips">
  <img src="assets/vibra/app-match.jpg" width="24%" alt="A match post with player stats">
  <img src="assets/vibra/app-compare.jpg" width="24%" alt="Comparing a shot side by side with a coach's">
  <img src="assets/vibra/serve.gif" width="24%" alt="Serve analysis: pose and ball tracked through a padel serve">
</p>

Prop your phone against the glass, play your match, and Vibra turns it into highlights, stats and side-by-side comparisons with a coach's shots. Raise both arms in a Y after a good point and it clips that one too. It's live on the [App Store](https://apps.apple.com/gb/app/vibra-padel/id6758625553), and you can see what players make with it on [Instagram](https://www.instagram.com/vibrapadeluk/) and [TikTok](https://www.tiktok.com/@vibrapadeluk4).

I joined in January 2026 and lead the computer vision: finding the ball and four players in footage from a phone wedged in the corner of the court, mapping them onto the court, and breaking down serves (that's the clip on the right).

### Some things I've built

- [Robotics-Research](https://github.com/joshkaura/Robotics-Research): calibrating a laser scanner to a welding robot to about half a millimetre, from real scans of shiny metal that bounces the laser everywhere. Start here.
- [AI-Tennis-Analysis](https://github.com/joshkaura/AI-Tennis-Analysis): started from a popular tracking tutorial, then I swapped its court mapping for a homography. The error on the court lines dropped from 1.8 m to 3.5 cm.
- [AI-Golf-Swing-Analysis](https://github.com/joshkaura/AI-Golf-Swing-Analysis): finds the phases of a golf swing from one phone video. On the sample clip it puts impact on the first frame after the club meets the ball.
- [Penalised-Regression](https://github.com/joshkaura/Penalised-Regression): my Durham dissertation on ridge and lasso. Re-running it two years later, I found a bug in my own results, so it now has an errata.
- [Flow_Navigation_RL](https://github.com/joshkaura/Flow_Navigation_RL): my RL agents lost to a policy that picks moves at random. Working out why turned out to be more interesting than the agents.

I like hard problems and I take on contract work. More on [my site](https://joshkaura.github.io), and the easiest way to reach me is [LinkedIn](https://www.linkedin.com/in/josh-kaura-21716a1a5/).
