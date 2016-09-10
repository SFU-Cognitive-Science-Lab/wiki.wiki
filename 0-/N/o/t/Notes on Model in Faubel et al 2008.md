--[[User:BillChen|Bill]] 20:07, 30 March 2010 (PDT) I'm putting this on hold until I know more. Too much is going on here.
--[[User:BillChen|Bill]] 19:51, 23 March 2010 (PDT) It seems like the google chart request doesn't like extra long LaTex codes (again, I blame this on the authors for not breaking up their equations; also on Gordon being two lazy to actually get Tex and rely on google instead), so I had to come up with a work around for it (namely separate one equation into two requests). 

=Kernels and threshold functions=

==Size dimension and aspect ratio dimension (kernel for 1D)==
:<math>w_f(x-x') = w_{excl,1}e^{-\frac{(x-x')^2}{2\sigma_{exc,1}^2}}-w_{inh,1}</math>.

* Gaussian excitatory interaction kernel and constant inhibitory interaction. See Thelen et al 2001.

==Colour dimension with multiple colours (kernel for 2D)==
:<math>w_f(x-x') = w_{exc,1}e^{-\frac{(x-x')^2}{2\sigma^2_{exc,2}}}-w_{inh,2}e^{-\frac{(x-x')^2}{2\sigma^2_{inh,2}}}-w_{inh,3}</math>

* "we enable multi-peak solutions by using a difference of Gausian interaction kernel together with a constant inhibitory component"

==Sigmoid threshold <math>\sigma</math>==
:<math>\sigma_i(u) = \frac{1}{2}(1+\frac{\beta _iu}{1+\beta _i|u|})</math>

* <math>u</math> is the activation level
* <math>\beta_i</math> determines the degree of nonlinearity. i is the dimension index.

=Field activations=

==Intra-field interaction (self activation)==
:<math>W_f(x, t) = \int{dx'w_f(x-x')\sigma_1[u_{f, l}(x', t)]}</math>

==Across label competition==
:<math>W_{across\;labels_{f, l}}(x,t) = w_{inh,4}\sum_{l'(\neq l)}\int{dx'\sigma_2[u_{f, l'}(x',t)]}</math>

* mediated by inhibitory interaction, scaled to the total thresholded activation, with a relatively soft sigmoid, <math>\beta_2</math>

==Across feature activation==
:<math>W_{across\;features_{f, l}}(x,t) = w_{exc,2}\sum_{f'(\neq f)}\int{dx'\sigma_2[u_{f', l}(x',t)]}</math>

* Across feature dimensions, dynamic fields representing the same label value are mutually excitatory, boosting their respective competitive advantage

=Preshaping=
:<math>\tau\dot{p}_{f,l}(x, t)=\alpha_{user}\:\alpha_{f, l}\:\lambda_{event, f, l}(t)(\lambda_{build}\sigma_1 [u_{f,l}(x, t)]+</math>
:<math>\lambda_{decay}(1-\sigma_1[u_{f,l}(x, t)]))\times(-p_{f,l}(x,t)+sigma_1[u_{f,l}(x,t)])</math>

* The memory dynamics is a simple relaxation to the sigmoided input driven by <math>-p+\sigma_1(u)</math>.

* <math>\alpha</math>: Parameters to turn memory update on and off. <math>\alpha\in\left{0, 1\right}</math>. 

* <math>\alpha_{f, l}</math> is a peak detection, "built by integrating over the sigmoided activation field and normalizing the response to either 0 or 1.

* Memory trace updated only during a short time interval after a peak has appeared in the activation field. This is implemented by the time-varying parameter, <math>\lambda_{event,f,l(t)}</math>:
:<math>\tau_{event}\dot{\lambda}_{event,f,l}(t) = -\lambda_{event,f,l}(t) +\triangle(\alpha_{f,l}(t))</math>


: <math>\lambda_{event}</math> always approaches the current <math>\alpha_{f, l}</math> (a peak detector that's set to 0 or 1) at a rate of <math>\frac{1}{\tau_{event}}</math> multiplied by the current <math>\lambda</math>.


In English, the current rate of change of the preshape field activation is:

: Driven by (- p + s(u)))

: (peak detection value * user input * a number that gradually approaches the peak detection value


: build factor * s(u) + decay * (1 - s(u))


p: current preshape field activation
u: current feature-label field activation
s: sigmoid


=The decision layer=

:<math>\tau\dot(u)_{dec}(l,t)=-u_{dec}(l,t)+h_2+\sum_{f}S_f(l,t)-w_{inh,5}\sum_{l'(\neq l)}\sigma_4[u_{dec}(l',t)]+w_{exc,3}\sigma_4[u_{dec}(l,t)]</math>

=Complete label-feature dynamics=

:<math>\tau\dot{u}_{f,l}(x,t)=-u{f,l}(x,t)+h_f+h_{recog,f}\alpha_{recog}+h_{learn,f,l}\alpha_{learn,l}+ \omega_{input,f}S_f(x,t)+W_f(x,t)-W_{across\;labels{f,l}}(x,t)</math><math>+W_{across\;features{f,l}}(x,t)+w_{preshape}p_{f,l}(x,t)(1-\sigma_3[u_{dec}(l,t)])(1-\alpha_{learn,l})-W_{dec}(l,t)</math>

=Recognition=
:<math>\tau_\omega\dot{\omega}_{input,f}=-\omega_{input,f}+\omega_{base,f}\left(1-\alpha_{recog}+\sum_{l}\sigma_4(u_{dec}(l,t))\right)</math><math>+\omega_{up,f}\alpha_{recog}\left(1-\sum_{l}\alpha_4(u_{dec}(l,t))\right)</math>

==Learning==