---
layout: about
permalink: /
title: <strong>Mayank</strong> Mittal
description: Graduate Student | ETH Zurich | NVIDIA

profile:
  align: right
  image: prof_pic3.jpg
  address: #mention address

news: true
social: true
years: [2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019, 2018]
---

I am a PhD student at [ETH Zurich](https://ethz.ch/en.html), advised by [Marco Hutter](http://www.rsl.ethz.ch/), and a Senior Research Scientist at [NVIDIA](https://www.nvidia.com/).

My research is driven by a central question: How can robots coordinate multiple parts of their bodies for simultaneous interaction with the environment? I explore this question through large-object manipulation, where an object's size and dynamics often demand coordinated whole-body dexterity and control.

<!-- Over the span of my career, I have had the opportunity to work with some amazing robotic groups
on many different robotic platforms.
I have been a visiting intern at the [Vector Institute](https://vectorinstitute.ai/),
a research intern at [NNAISENSE](https://nnaisense.com/), and a part-time research engineer
at [ETH Zurich](https://ethz.ch/en.html). During my Bachelor's at [IIT Kanpur](http://www.iitk.ac.in/ee/), I worked
at University of Freiburg, Germany with [Abhinav Valada](http://www2.informatik.uni-freiburg.de/~valada/) and [Wolfram Burgard](http://www2.informatik.uni-freiburg.de/~burgard/).
I also founded the [AUV-IITK](https://auv-iitk.github.io/#/landing-page) team. -->

At [NVIDIA](https://www.nvidia.com/), I am the primary developer of [NVIDIA Isaac Lab](https://developer.nvidia.com/isaac/lab), an open-source framework for robot learning in simulation. I built its core infrastructure for environment designing and large-scale training, and continue to shape its technical direction.

If something you have been working on connects with my research and gives you an idea for working together, I'd love to hear about it. Feel free to [send me a short note](mailto:mittalma@ethz.ch) with a link to your project.

<!-- _Shameless promotion:_  
For undergrad/graduate students at [ETH Zurich](https://ethz.ch/en.html): In case you are looking for semester projects or master thesis, please check [here](https://rsl.ethz.ch/education-students.html) for available projects with me and other amazing people in our group! -->

<div class="post">

  {% if page.news %}
    {% include news.html %}
  {% endif %}

</div>

---

{: #publications}
## __selected publications__

{% for y in page.years %}
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}
