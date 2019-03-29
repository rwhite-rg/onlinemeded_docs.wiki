# Synopsis

This article is designed to inform the reader of what set of technology tools are possible and what I'd choose for a tech stack based on my analysis.

# Details

## Potential Tech

There's quite a lot of potential out there for various aspects and technology.  If we separate front-end from back-end (ie, "headless"):

For the front-end, choices include:
* React JS
* Vue.js
* Angular
* Node.JS
* Bootstrap

For the back-end, choices, include:
* PHP
    * Example frameworks include Laravel Lumen, Zend Framework
* Java
    * Like Spring Boot
* Python
    * Like Django

If we decided to not go "headless", we could use:
* Wordpress (yuck)
* Drupal
* Laravel

## My Choice For Tech Stack

I believe that choice is highly dependent on the skill set of the team members involved with not only creating this project, but also maintaining it.  This kind of product may have a significant longevity so we should choose a tech stack that should stand the test of time.  Based on my own personal preference and what I've observed of popular tech currently being used, I'd choose to go headless, with the following tech:

* Front-end: React JS (popular these days)
* Back-end: PHP w/ Laravel (or Laravel Lumen)

...but again, this would depend on what the team wants to do.

Lately, I've been working with Spring Boot (ie, Java) and I've found that the IoC implementation in Spring Boot is very clean and easily usable.  It makes for a good alternative if the product goes that direction because Java is VERY robust and likely to be fashionable for a while.

If we needed a means for a product team to alter content themselves, though, we should potentially think about using Drupal for that.  It'll allow content creators the opportunity to modify content on the site without our input and feedback.