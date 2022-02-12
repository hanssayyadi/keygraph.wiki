# KeyGraph: A Graph Analytical Approach for Fast Topic Detection

People:
* [Hans Sayyadi](http://www.linkedin.com/in/hanssayyadi)
* Louiqa Raschid
* Matthew Hurst
* Alexey Maykov

Topic detection with large and noisy data collections such as social media must address both scalability and accuracy challenges. KeyGraph is an efficient method that improves current solutions by considering keyword co-occurrence. We show that KeyGraph has similar accuracy when compared to state-of-the-art approaches on small, well-annotated collections, and it can successfully filter irrelevant documents and identify events in large and noisy social media collections. An extensive evaluation using Amazon's Mechanical Turk demonstrated the increased accuracy and high precision of KeyGraph, as well as superior runtime performance compared to other solutions.

Download source code in Java:
[https://github.com/hanssayyadi/keygraph](https://github.com/hanssayyadi/keygraph)

Publication:
* H. Sayyadi, L. Raschid. "A Graph Analytical Approach for Topic Detection", ACM Transactions on Internet Technology (TOIT), 2013. ([DOI=10.1145/2542214.2542215](https://dl.acm.org/doi/10.1145/2542214.2542215))
* H. Sayyadi, M. Hurst, and A. Maykov. "Event Detection and Story Tracking in Social Streams", in Proceeding of 3rd Int'l AAAI Conference on Weblogs and Social Media (ICWSM09), May 17 - 20, 2009, San Jose, California. ([pdf](http://www.cs.umd.edu/~sayyadi/files/papers/9-sayyadi-EventDetection_KeyGraph_ICWSM09.pdf))

Example of a KeyGrpah with extracted topics/events:

![keygraph](https://user-images.githubusercontent.com/86329634/153729568-f88be9c1-ee67-45cd-a160-fe27553fbdd9.jpeg)


Here is also the number of documents per day for the topic US Presidential Election found by KeyGraph (each color shows a subevent) versus Google Trends(here) for the query "2008 Presidential Election":

![googletrends](https://user-images.githubusercontent.com/86329634/153729572-0424f63b-dd78-4488-87ca-b40da860a85b.jpeg)

