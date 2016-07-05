Welcome to the DHOxSS2016 wiki!

To Do's and major issues being tracked in Zenhub

## 5 July 2016
## Notes on how I cleaned the files in the "Open Refine" outputs:

**Splitting the box/folder/letter column**

When I sat down to work on this tonight, I suddenly remembered the .split() recipe.  It works the same way as "split column on..." but it gives you much more control over what you can do.  You can also combine it with other "ingredients" (e.g. .replace)

If you split something on itself, it splits it into an array (nb, this is v. pythonic).  So, if you just want one aspect of the list, you need to call its index. Index starts at 0 - again, v. pythonic.

value.split('\n')[1]
tried 
value.split('to')
	Faceted to check - noticed some weird "n's" and other htings
	BUT
	split on people named "crofton'
	
Changed to value.split(' to ')[1]
facet
it worked!

need to clear out the names from the senders now
made a transform
value.split(" to ")[0]

Now need to clear out the notes
'('+value.split(" (")[1]
	- this splits it out on the paren -- but also replaces the paren

Now to delete the notes

At step 21 - done with the index information

Moving on to column 2

Clustering organization 
	- used metaphone - this worked fairly well
	



## [old] Notes [that can probably be deleted]:
Zenhub only works with Chrome and Firefox - and will need to be installed on the Oxford computers

Use scenarios:
- could base on Virgil & Thomer report? this is very specific to mega-large projects though
- Someone who wants to visualize punctuation:
https://medium.com/@neuroecology/punctuation-in-novels-8f316d542ec4#.ekcsuz39b
- Someone who wants to create social networks of who talks to who
- Someone who wants to do topic modeling?

OR day could involve general metadata cleaning so that everyone's more or less doing the same thing.