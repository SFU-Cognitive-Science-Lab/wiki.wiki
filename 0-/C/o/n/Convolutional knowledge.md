==Convolution (For Grad''e'' School Students)==

To get the nth term in a convolution of series a and b:
* For each element in a, find the corresponding element in b by counting k steps backwards from the nth term (the nth term itself included), where k is the position of the element taken form a. If the element exist in b, multiply the element from a and the element from b together.
* Add the result form each element together.


'''The following section uses Matlab syntax, therefore * means multiplication. Otherwise, * should be the symbol for convolution on this page.'''


To convolve a = [1 2 3] with b = [5 6]:


(count back k from the 1st position in b)

c[1] = a[1] * b[1] + a[2] * b[0] + a[3] * b[-1] = 1*5 + 2*0 + 3*0 = 5


(count back k from the 2nd position in b)

c[2] = a[1] * b[2] + a[2] * b[1] + a[3] * b[0] = 1*6 + 2*5 + 3*0 = 16


(count back k from the 3rd position in b)

c[3] = a[1] * b[3] + a[2] * b[2] + a[3] * b[1] = 1*0 + 2*6 + 3*5 = 27


(count back k from the 4th position in b)

c[4] = a[1] * b[4] + a[2] * b[3] + a[3] * b[2] = 1*0 + 2*0 + 3*6 = 18


As we can see, if we count back from the 5th position in b, we will never reach any actual element in b. The result of convolving a and b is therefore:
[5 16 27 18]

'''Try it yourself!''' Type ''conv([1 2 3], [5 6])'' into Matlab and see what happens!


'''Visualization''' Can you see how the series b is "backing into" the series a?
http://cslab.psyc.sfu.ca/wiki/index.php/Image:Backing.png

'''The section above uses Matlab syntax, therefore * means multiplication. Otherwise, * should be the symbol for convolution on this page.'''

==Convolution (For Social Science Stats Students)==

A moving weighted average is a convolution.

In this case, the kernel of the convolution is the weights for the moving average.

==More Convolution==

In the general case convolution is intuitively similar to function composition in that you apply the convolution operation to functions f and g and therefore produce f o g. It is a process which essentially blends two functions. 

On Wolfram's mathworld it was expressed nicely: "A convolution is an integral that expresses the amount of overlap of one function  as it is shifted over another function . It therefore "blends" one function with another."


Here's the basic definition for a convolution:

:<math>(f*g)(x) \equiv \int f(\tau)g(x-\tau)d\tau.</math>

''Note'': <math>\tau</math> is a dummy variable. x is how much one function is "backing off" into another function (the x here corresponds to the n in the discrete example given above; <math>\tau</math> corresponds to k in the discrete example), or in the case of two gaussian functions, the offset between their centers.


For our purposes we are looking at functions with similar properties to gaussian distributions so we can use them to get a sense of how convolution works. 



For anyone interested, here is a little matlab setup that will get you started exploring. You'll need to have access to gauss.m.

a = 100  % the mean of the probability density function f
b = 50 % the STD of f
c = 100 % the mean of the probability density function g
d = 25 the STD of g

%change the range of the function if you want
subplot(1,3,1),plot(gauss(1:200,a,b)),subplot(1,3,2),plot(gauss(1:200,c,d)),subplot(1,3,3),plot(conv(gauss(1:200,a,b),gauss(1:200,c,d)))


Convolving two gaussians will always result in another gaussian with the same mean and STD = STD(F) + STD(g). There are lots of other accessible descriptions of convolutions resulting from functions with a variety of descriptions (ie. chi^2, Poisson, exponential...)



I'm going to look at some DFT papers and find some where they introduce the concept of convolution into their models. 

'''Looks like we'll have one convoluted model!!'''