# Synopsis

This article is designed to tell the reader what pressing questions I'd ask before starting on this project.  These questions may be key to giving the correct product to the stakeholders without being subjected to costly repetition during the UAT step.

# Details
Questions I'd ask:
* What tech is behind the videos?
    * Is it black box software or can I have access to the code for the player?  If it's black box, I'll need to know how to include and call the software.
    * What's powering the course content? (like SCORM XML or other LMS video content)
* Do we need to be 508c compliant?
    * Do we need special screen reader tech to test with?
    * Do we need it validated against a testing tool to make sure it works for people w/ special needs?
* Are there any special gotchas that we have to be aware of?
    * Like:
        * search engine optimization?
        * traffic tracking?
        * hotspot analysis?
* What is the shopping cart icon for on the video screen?  Do we have to track cookies for some sort of E-Commerce feature?
* Is there some sort of single sign-on factor to track via cookies and what form would those cookies take?
* What kind of system do we need?
    * API on the back-end with RESTful endpoints?  Or pure front-end/back-end combo code to support?
* What code libraries are already available from previously developed projects using the tech stack we intend to take advantage of?
    * Documentation for code libraries?
    * Do we have time to review/refactor the code libraries to improve while we create this project?
* What's the anticipated amount of concurrent traffic we're expecting?
    * Do we have access to cloud support and can it expand via horizontal scaling to handle traffic without us managing it manually?
* What UX is expected from the first iteration on the project
    * the mock-up has no interactibility so we can't determine that from the mock-up
    * is this for Minimum Viable Product and there's very little UX involved?
* How will the questions be answered on the front-end?
    * the mock-up doesn't show any kind of form for the user to fill out or any kind of multiple choices from which to choose
* Where does the data need to reside?
    * Will this data be passed to a microservice that saves the data for us?
        * For example, within a graph DB like Cassandra that's accessed via microservice?
* What kind of logging is required?
    * How will the logging be setup and saved?
        * like using RabbitMQ events to consume via a worker process to congregate logs from across multiple products?
* What are the links for all the images and hrefs?
* Is there mobile support?
    * Does it need to be Responsive and react well to all screen sizes?
* What does the notes module need to do?
    * Do we need to track history?
    * Will it be in a separate window?
    * Will it be in a pop-up inside the course content window?
* Where will the video content live?
    * Amazon S3?  Database?  Local file on server?