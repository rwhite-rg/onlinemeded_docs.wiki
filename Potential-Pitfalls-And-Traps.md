# Synopsis

This article is designed to inform the reader of what potential pitfalls and traps we anticipate for this project.  Also, I intend to give potential solutions to these pitfalls where appropriate.

# Details

## 508c compliance

### Problems

Based on how fancy the stakeholders need the UI/UX to be, it may cause issues with 508c compliance for the site.  For instance, some controls on the page might not be easily parsed by a screen-reader in certain situations.  Also, the video may have subtitles available for those with hearing impairment.

### Potential Solutions

* We may need to include some form of conditional CSS in order to expose workarounds for controls and UX that may have problems with screen readers.
* We may need to create a custom stripped down version of the page in order to allow those with special needs the opportunity to use the product.
* I'm not sure what we can do with a lack of subtitles - there may be some technology that I'm not immediately aware of to potentially solve that problem.  Asking around of teammates and product managers may shed light on that potential problem.

## Concurrent Processes (web traffic)

### Problems

Lots of people may be trying to view the video content and answer questions all at the same time, causing problems with latency.

### Potential Solutions

We'll need to optimize our content access (see [[Scaling Concerns|Scaling-Concerns]] page for more ideas on this).  Also, we may need to code around it to handle exceptions that might come up from latency.  The DevOps crew may also be able to show custom pages to people having problems loading the page to inform them that there's some problems and to be patient.  This would manage users' expectations.

## Deadlines

### Problems

There's two factors to be aware of for deadlines:
* This project may have a specific due date which makes things problematic.  If that's the case, 
* Not only this project may have a due date - other projects on the horizon may become higher priority and cause resources to have to be passed to another project that could impact this one.  

### Potential Solutions
* If there are deadlines in place for the project, we may need to evaluate the amount of time and complexity is involved and bring up those issues sooner rather than later.  Getting help or fine-tuning the specifications would be VERY important to managing timelines for the project.
* We'd need to make sure that someone has a clear vision of those projects and can anticipate when those priority clashes can occur.

## Security

### Problems

There could be the possibility of less scrupulous individuals (or groups) that may try to cause problems with the site by hitting the video content really hard.  Either through multiple computers or many windows on the same computer.  In other words, DDOS attacks...

### Potential solutions

Some ideas:
* We could institute some sort of Captcha access for the videos
* We could block IPs hat have repeatedly refreshed the page and accessed the video a lot
    * Logging is especially important for something like this
* We could detect that a certain IP was accessing a ton of video content at the same time and block that IP address