# Politics.com informal political sentiment/stance corpus

A collection of informal political discussion posts scraped from politics.com in 2005. 

https://web.archive.org/web/20050827042651/http://www.politics.com/


The posts.json file contains full posts labeled by the thread they occurred in, the topic of the thread, the index of their ordering within the thread, the user id and username of the poster, the self-described political affiliation of the poster, and the text of the post. The political affiliation is drawn from the user's profile, which was a free text field. In most cases ("democrat", "replublican", "liberal", "conservative") these are maintained verbatim. In some cases, entries were manually adjusted to "left", "right", "l-fringe", or "r-fringe". In cases where annotators were unable to determine affiliation they affiliation is "unknown". 


The textchunks.json file contains the same information, but broken into smaller "chunks" representing portions of a single post that may be quoted from previous posts. HTML tags, quotes, text features, and string comparisons, were used to identify places where a poster quoted a previous quote in their post. 


Please use the following citation if you publish research using this corpus:

```
@inproceedings{Mullen2006API,
  title={A Preliminary Investigation into Sentiment Analysis of Informal Political Discourse},
  author={Tony Mullen and Robert Malouf},
  booktitle={AAAI Spring Symposium: Computational Approaches to Analyzing Weblogs},
  year={2006},
  url={https://api.semanticscholar.org/CorpusID:6570757}
}
```

https://www.researchgate.net/publication/221250715_A_Preliminary_Investigation_into_Sentiment_Analysis_of_Informal_Political_Discourse