If you're going to use random number, it's a good idea to put the following two lines into your startup.m

  session_stream = RandStream('mt19937ar','Seed',sum(100*clock))
  RandStream.setDefaultStream(session_stream);

Current page is under construction. It is intended to be a quick summary of this article: [http://blogs.mathworks.com/loren/2008/11/05/new-ways-with-random-numbers-part-i/]