## Cubic Interpolator

motion has a cubic interpolator where points off the trajectory planner are interpolated along a cubic spline.

The interpolator code is here:

[http://git.linuxcnc.org/gitweb?p=linuxcnc.git;a=blob;f=src/emc/kinematics/cubic.c;h=fe5798bf19cd52c56330a7cab216c2b473569979;hb=534777ba7e9346f2aa5affc33e01fcc8405a76ed](http://git.linuxcnc.org/gitweb?p=linuxcnc.git;a=blob;f=src/emc/kinematics/cubic.c;h=fe5798bf19cd52c56330a7cab216c2b473569979;hb=534777ba7e9346f2aa5affc33e01fcc8405a76ed)

There's a reference in the code to a unpublished paper by Curtis Wilson, Delta Tau systems which cannot easily be found. Curtis was so nice to mail me this paper and concise version thereof.

Due to wiki upload size limits, the PDF scans are stored here:

[http://static.mah.priv.at/public/Contour_Point_Spacing.pdf](http://static.mah.priv.at/public/Contour_Point_Spacing.pdf)

[http://static.mah.priv.at/public/ASPE_Contouring_Paper.pdf](http://static.mah.priv.at/public/ASPE_Contouring_Paper.pdf)

- Michael
