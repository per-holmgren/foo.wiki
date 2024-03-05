# Random text
Over a decade ago, Spotify Engineering published an article called ['In praise of boring technology'](https://engineering.atspotify.com/2013/02/in-praise-of-boring-technology)
discussing their use cases for mature and proven technologies such as DNS and PostgreSQL.  The fundamental idea of using well-known base technology to implement
mission critical systems rather than the latest and greatest tech still applies to this day and still brings benefits to financial messaging environments.

## The constraints
Building messaging systems for financial environments means having to meet non-functional targets set by various compliance, audit and information security stakeholders,
targets which often enough make it difficult to implement the solutions required by business.  For example, if your new system uses a new programming environment then
you will have to ensure that this new environment meets all restrictions and requirements set forth by the above groups.  What is  worse, this is not just a one-time
effort: you will have to continuously monitor both your application and the resources it uses to ensure you stay within defined guidelines. And when the fertilizer
meets the air conditioning and a new vulnerability is made public you then have the responsibility to hunt down the applicable updates or patches to not only your own
system but also all of its dependencies down to the programming environment runtime.

### An example
As an example, consider the interface software provided by SWIFT to connect to the SWIFT Network.  This 



```{.javascript}
#!jjs

```