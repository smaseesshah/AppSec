## Lab#1: Unprotected admin functionality (Level: APPRENTICE)

### Description of Lab:

This lab has an unprotected admin panel.

Solve the lab by deleting the user `carlos`.

### What I did Payload/technique:

the lab was simple. I just open [web-security-academy.net/robots.txt](http://web-security-academy.net/robots.txt) and then see there is an endpoint which is disallow for the SEO agent .[web-security-academy.net/administrator-panel ](http://web-security-academy.net/administrator-panel)by opening the endpoint i got the admin access and thus deleted user `carlos`

### What I learned:

hiding sensitive files inside public files helps attacker to map the website hidden directories etc.

access controls are mandotory we cannot rely on that a user not knowing a url this is not a good security implementation.

### Secure fix:

Use strong authentication mechanism for sensitive endpoints and also strong RBAC so that ordinary user cannot modify things that an admin can do.

## Lab#2: Unprotected admin functionality with unpredictable URL (Level: APPRENTICE)

### Description of Lab:

This lab has an unprotected admin panel. It's located at an unpredictable location, but the location is disclosed somewhere in the application.

Solve the lab by accessing the admin panel, and using it to delete the user `carlos`.

### What I did Payload/technique:

I look at the Javascript as the lab description said that the admin panel endpoint is located somewhere in the application and i just look at the JS and find the endpoint .[web-security-academy.net/admin-d5skxw](http://web-security-academy.net/admin-d5skxw) and thus deleted the user `carlos.`

### What I learned:

I learned the same thing simply hiding sensitive urls in public endpoint doesn't make the website secure.

We should not sent any sensitive things or information to the browser by client side codes because they can easily be seen by an attacker.

### Secure fix:

same as the above but for administrator priveleges. the server should explicitly send the javascript, links, routing paths to those users who have been verified to have that priveleges.

## Lab#: (Level:)

### Description of Lab:

### What I did Payload/technique:

### What I learned:

### Secure fix:
