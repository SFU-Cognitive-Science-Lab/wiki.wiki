== Analysis by Michael and Kim, August 13 ==

=== Probability Fixation Graphs ===

These are 4 graphs of the probabilities of fixation on a specific feature at a specific time during the experiment:
*File: SVN\individuals\michael\8020analysis\ProbFixByCat
*Call: [finalFirst, finalLast] = ProbFixByCat(2, 72, 200, '8020')

[[images/8020ProbFix.png]]


=== Accuracy ===

This is comparing the accuracy of category A and category B, pre and post CP. Script used: CategoryErrors8020

    subject    preCP A     postCP A       preCP B     postCP B
    9001       0.80645            1           0.5            1   
    9002       0.57143        0.975           0.6          0.5   
    9004        0.6875        0.975       0.33333      0.82353   
    9006       0.70833            1           0.5            1   
    9007       0.86047            1       0.42857            1   
    9008       0.83333            1       0.41935            1   
    9009       0.81579      0.95946       0.36364      0.92308   
    9011       0.91176            1       0.33333      0.85185   
    9013          0.75      0.97333       0.36364            1   
    9014       0.78261      0.98701         0.375         0.95   
    9015       0.89474      0.98765       0.46154         0.95   
    9016       0.87931            1       0.42857      0.95833   
    9017       0.87671      0.98718          0.55            1   
    9018       0.86408            1       0.46875      0.63636   
    9019       0.70833      0.97403          0.25      0.95455

   Averages:   0.79545      0.98789      0.41764      0.89255

   Pre cp acc overall: 0.7197     Post cp acc overall: 0.97017

Subjects went from a preCP acc of 72% to a postCP acc of 97%. There were only 3 subjects that made no post CP errors at all. Before reaching criterion point, subjects were MUCH better at category A (80%) than category B (42%) -- I suspect we'll find some learning points for category B1 or B2 that are after the criterion point. After reaching criterion point subjects were still better at category A (99%) than category B (89%). 

=== Optimization ===

This is '''optimization over the entire experiment split pre and post CP'''. Script used: OptimizationStats8020

         SUBJECT        CP      postCP ACC    preCP OPT    postCP OPT
         9001           38            1       -0.36799     -0.0060234
         9002           12      0.89583        0.30197        0.73347
         9004           22      0.94845       -0.10802      -0.045979
         9006           29            1       -0.12915        0.40251
         9007           55            1      -0.015258       -0.16122
         9008          139            1        0.23158        0.17971
         9009           95      0.94792         0.1122        0.14647
         9011           84      0.95833     -0.0039639        0.21842
         9013           56      0.97917        0.34728         0.6044
         9014           31      0.97917        0.25249        0.13597
         9015           71      0.97917       0.032954        0.22871
         9016           72      0.98958        0.25239        0.55665
         9017           93      0.98958        0.47304        0.59849
         9018          129      0.91667        0.30619        0.55694
         9019           30      0.96875        0.27635        0.58458

         averages:  63.733      0.97017         0.1308        0.31554

Subjects took an average of 64 trials to hit criterion. Before learning, optimization was an average of 0.13 and after learning, 0.31. This seems rather low to me. '''Ask Michael what the ET3 numbers are.'''

----

This is '''optimization stats over the entire experiment split into categories for pre and post CP'''. Script used: CategoryOptimization8020

    subject    preCPAOpt    postCPAOpt    preCPBOpt     postCPBOpt 
    9001        -0.59019      -0.363        0.68747              1
    9002         0.58617     0.98579       -0.19538       -0.51235
    9004        -0.29897    -0.16747        0.53952        0.50886
    9006        -0.14063     0.35583      -0.076363        0.57521
    9007       -0.061034    -0.19854        0.16369      -0.046913
    9008         0.33858     0.26924       -0.15364       -0.30371
    9009         0.16413     0.12816       -0.10705        0.21014
    9011        0.046542     0.20243       -0.23293        0.27835
    9013         0.37153     0.74085         0.2449       0.050585
    9014          0.3811     0.17015       -0.17005    -0.00076248
    9015       -0.025698     0.18287        0.29012        0.45793
    9016          0.3331     0.72951       -0.10768       -0.19241
    9017         0.72583     0.79102       -0.49072      -0.051305
    9018         0.48729     0.82898       -0.43332       -0.45965
    9019         0.32668     0.71736       0.034793       0.053466

 averages         0.17629      0.35821  -0.00044238       0.1045

Before learning, subjects are slightly but not very optimized (0.13). They are more optimized to category A trials (0.18) and are not optimized to category B trials (essentially 0). After learning, subjects optimize a little (way less than I expected -- 0.31). They are still more optimized to category A trials (0.36) than to B trials (0.10). Optimization to both categories jumps from pre to post.

----

This is the '''post CP optimization in the last four blocks''' for 8020 (also categories) and ET3. Gnarly call: Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2}, @OptimizationExtractor, {2}, @ExcludeNone, {}, @BinTo, {4}); (the cat specific calls are @SelectCP, {2, 'A1', 'A2'} and @SelectCP, {2, 'B1', 'B2'})

      8020 All Cat     8020 Cat A       8020 Cat B       ET3 (not a sql call)
 
      0.25807          0.25044          0.10097          0.306636346
      0.26097          0.31697          0.05642          0.374462809
      0.34647          0.39635          0.11465          0.408617372
      0.39341          0.44262          0.15871          0.472614058

Overall in 8020, subjects have optimized a bit when they get to the CP block (0.258) which is about the same as block 2 (.260). There's a big jump between 2 and 3 (0.35) and a bit of an increase by the last block, block 4 (0.39). This doesn't quite follow ET3's optimization: in ET3 there was a more gradual increase over these four blocks, and optimization is a bit higher. We would expect optimization to be a bit higher in ET3 compared to the OVERALL category optimization in 8020 if subjects are optimizing to the 80 categories (A) and not the 20 categories (B). So let's look closer....

Category A optimization goes (.25) to (.32) to (.40) to (.44) --> here we see the biggest jump is between blocks 2 and 3 again, but there's also a big jump between 1 and 2. But the amount of increase is greater than ET3 (if we think in absolute values). 
Category B optimization goes (.10) to (.06) to (.11) to (.16) --> here, blocks 1 and 3 are essentially the same, and there's a dip in block 2. ODD? That's what makes the overall pattern of increase different than ET3. 

=== Fixation duration ===

This is comparing total average fixation duration for all subjects (learners and non). Script used: ET3and8020CompareTotalDuration

         9001      0.31268
         9002        1.508
         9003       1.0801
         9004       2.2455
         9005       1.1549
         9006       2.0086
         9007       2.7117
         9008       1.6055
         9009       1.1406
         9010      0.37531
         9011       1.2786
         9012       1.0893
         9013      0.89306
         9014       2.3138
         9015       2.1355
         9016       2.7552
         9017        1.067
         9018       1.4909
         9019        1.809

         Average for 8020: 1.52501071224518
         Average for ET3: 2.59487728382908

=== Probability of Fixation Duration ===

The scripts for these are for old data. Gordon is looking for them so that we can look at them for guidance on how to make scripts that will take information from the new gnarly sql setup majigything.