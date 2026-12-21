---
layout: archive
title: "Extracurriculars"
permalink: /extracurriculars/
author_profile: true
---

## Athletics
I have always been passionate about sports. I love being physically active, whether through running or cycling.  
Back in IIT Madras, I competed as a middle-distance runner in the 400m, 800m and 1500m events. In 2023–24, I served as the Women's Captain of the IIT Madras athletics team and led our contingent to the Inter-IIT Sports Meet. 
<div class="ps-slider">
  <button class="ps-btn ps-prev" onclick="psSlide(this,-1)" aria-label="Previous photo">&#10094;</button>
  <div class="ps-track">
    <div class="ps-slide"><img src="/images/athletics1.jpg" alt="Athletics photo 1"></div>
    <div class="ps-slide"><img src="/images/athletics2.jpg" alt="Athletics photo 2"></div>
    <div class="ps-slide"><img src="/images/athletics3.jpg" alt="Athletics photo 3"></div>
    <div class="ps-slide"><img src="/images/athletics4.jpg" alt="Athletics photo 4"></div>
  </div>
  <button class="ps-btn ps-next" onclick="psSlide(this,1)" aria-label="Next photo">&#10095;</button>
</div>
<style>
.ps-slider { position: relative; margin: 1em 0; }
.ps-track { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; scroll-behavior: smooth; scrollbar-width: none; border-radius: 6px; background: #f4f4f4; }
.ps-track::-webkit-scrollbar { display: none; }
.ps-slide { flex: 0 0 100%; scroll-snap-align: center; display: flex; align-items: center; justify-content: center; height: 420px; }
.ps-slide img { max-width: 100%; max-height: 100%; width: auto; height: auto; }
.ps-btn { position: absolute; top: 50%; transform: translateY(-50%); z-index: 2; width: 38px; height: 38px; border: none; border-radius: 50%; background: rgba(0,0,0,0.5); color: #fff; font-size: 18px; cursor: pointer; }
.ps-prev { left: 8px; }
.ps-next { right: 8px; }
@media (max-width: 600px) { .ps-slide { height: 260px; } }
</style>
<script>
function psSlide(btn, dir) {
  var t = btn.parentElement.querySelector('.ps-track');
  var w = t.clientWidth;
  var max = t.scrollWidth - w;
  var x = t.scrollLeft + dir * w;
  if (x > max + 5) { x = 0; }
  if (x < -5) { x = max; }
  t.scrollTo({ left: x, behavior: 'smooth' });
}
</script>