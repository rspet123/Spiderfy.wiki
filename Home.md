Version 0.0.1a

# Instructions
Run File

* Enter Artist (or artists) you'd like the web to start at
* Enter the "Depth" of the web, IE, how many artists we will check for collaborators. Having a depth of **n** does not mean that we will have **n** nodes, it means we will have _at least n_ nodes. We will have n + #collaborators of n nodes, but will end the search after n.
* Enter "Filter" this means that all nodes with a degree BELOW this number will be removed, making for a cleaner looking, yet sparser network. For example, with a Filter of 2, every artist that is not connected to at least 2 other artists OR has not done at least 2 songs with another artist in the network will be removed.

***

I would recommend a depth of >10 for more obscure artists, and <10 for more popular artists, as more popular artists frequently have more collaborators. Running a web with a depth of 100 on Porter Robinson will take just a few seconds, but the same search on Kanye West can take up to a few minutes.


***
## Examples
***

### Kanye West
<a href="https://ibb.co/mDdSnv8"><img src="https://i.ibb.co/X26Vny8/KanyeWeb.png" alt="KanyeWeb" border="0" /></a>

***

### Porter Robinson
<a href="https://ibb.co/xDjZ5g0"><img src="https://i.ibb.co/g3TYgWp/Porter-Web.png" alt="Porter-Web" border="0" /></a>

***
We can of course zoom in for a better look at our data
<a href="https://ibb.co/dWW30cB"><img src="https://i.ibb.co/Gxx1vJ7/Zoom.png" alt="Zoom" border="0"></a>