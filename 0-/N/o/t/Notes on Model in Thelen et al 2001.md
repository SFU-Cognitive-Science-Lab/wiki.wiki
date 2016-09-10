--[[User:BillChen|Bill]] 18:55, 23 March 2010 (PDT)Now with wiki embedded latex (with google charts or something like that, ask Gordon), but now it looks too small instead of too big.
--[[User:BillChen|Bill]] 00:20, 21 March 2010 (PDT) Another thought: We need latex for wiki. I joked to Gordon about it, and if he doesn't do that, I'll get my special squad to cut his head off.
--[[User:BillChen|Bill]] 20:08, 20 March 2010 (PDT) I'll find a way to fix the image size. For now just enjoy the extra clarity provided by large images.

=Equation Structure=
:<math>\tau\dot{u}(x, t) = -u(x, t) + S(x, t) + g_{intra-field} \left[ u(x'),x' \right] + q\xi(x, t)</math>

* -u(x, t) is a linear decay
* S(x, t) are the dimension inputs
* <math>g_{intra-field} \left[ u(x'),x' \right]</math> is the cooperativity of fields
* <math>q\xi(x, t)</math> is the gaussian noise

Note: The dot over u http://en.wikipedia.org/wiki/Newton%27s_notation

==Decay==

:<math>u(x, t)=\Delta u(x) e^{-\frac{t}{\tau}}+S_0(x)</math>

* <math>\Delta u(x)</math> is the change from u(x, 0) to S_0(x)

Question: Always the change from <math>S_0</math> to initial and uninfluenced by current t? If so, why?

* <math>\tau</math> is the amount of time during which the current activation level and the input level is reduced to 1/e (37%) of its initial value.

==Cooperativity (self activation)==

:<math>g_{intra-field} \left[ u(x'),x' \right]=\int w(x-x')f(u(x'))dx'</math>

Question: Why integration?

(1)Activation kernel: <math>w(x-x')=-w_i+w_ee^{-\frac{(x-x')^2}{2\sigma ^2_w}}</math>

* <math>w_i > 0</math> and <math>w_e > 0</math>, strength of inhibitory and exhitatory components (weights?)

* <math>\sigma_w</math>, size of excitatory region. According to the authors, this parameter that has something to do with the spatial spread of the activation, but I'm not sure how that mathematically works out. Since this looks like a Gaussian distribution [http://en.wikipedia.org/wiki/Gaussian_function], sigma^2_w should simply be the variance of the distribution. Although I'm not entirely sure what that means at this point.

(2) Threshold:
:<math>f(u) = \frac{1}{1+e^{-\beta u}}</math>

A sigmoid function. Not much to say about it. The power term of e determines the shape of the function, ranging from a step function shape to a linear function.

==Gaussian Noise==

:<math>q\xi(x, t)</math>

Not sufficiently explained in paper. Need to read other stuff.

==Field inputs==

:<math>S(x, t) = S_{task}(x, t) + S_{specific}(x, t) + S_{memory}(x, t)</math>

* <math>S_{task}</math> and <math>S_{specific}</math> are the parameters of the persisting task environment

* <math>S_{memory}</math> is the contribution to the current motor decision from the system's history

(1) <math>S_{task}</math>

:<math>S_{task}(x, t) = S_{task, 0} (e^{\left[-\frac{(x-x_A)^2}{2\sigma^2_{task}}\right]} - c_{A/B}e^{\left[-\frac{(x-x_B)^2}{2\sigma^2_{task}}\right]})</math>

Task inputs are the probabilities (gaussian) distribution in the field centered on two locations, x_A and x_B.

* <math>S_{task, 0}</math> is the dimension of the field expressing the tendency of the infant to go to B when A is cued or to go to A when B is cued, in other words, to "spontaneously" be pulled to one side or another. (direct quote. no idea what's going on at the moment)

* <math>C_{A/B}</math> is used to express any asymmetry in the task arrangement. For identical targets placed side-by-side, <math>C_{A/B} = 1</math>.

* <math>sigma_task</math> is similar to the sigma in the activation kernel equation. the parameter for spatial spread of the activation function, or the variance of the distribution.

(2) <math>S_{specific}</math>

<math>S_{spec}(x, t) = S_{spec, 0}e^{\left[-\frac{(x-x_{spec})^2}{2\sigma^2_{spec}}\right]}</math>

during the time interval \Delta T when such input is present and 0 otherwise.

Note: Similar to the task input, except there is only one location.

(3) <math>S_{memory}</math>

Overall structure
<math>S_{mem}(x, t) = S_{mem, 0}u_{mem}(x, t)</math>

Activation with growth and decay
<math>\tau_{mem}\dot{u}_{mem}(x, t) = -u_{mem}(x, t) + \Theta(u(x, t) - u_0)</math>

* <math>\Theta(u(x, t) - u_0) = 1</math> if <math>u(x, t) > u_0</math>, and 0 otherwise

* <math>\dot{u}_{mem}(x, t) = 0</math> aka no decay of memory between trials.