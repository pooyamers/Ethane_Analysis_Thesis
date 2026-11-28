# Ethane_Analysis_Thesis
BSc. Econometrics and Data Science Thesis: Non-parametric analysis of trends in atmospheric ethane and their relation to oil and gas production.

Abstract:

In this thesis, we model ethane trends in a non-parametric setting and investigate the relationship
between the estimated trends and crude oil and gas production in the U.S. To do this, we model
ethane measurements as the sum of a deterministic seasonality component, which we model using
M=3 Fourier terms, and a trend component. We model the trend using Local Constant Estimation,
where we select the optimal bandwidth using Modified Cross-Validation. We further construct
simultaneous confidence bands around our trend using the Autoregressive Wild Bootstrap (AWB).
We focus on four FTIR measuring stations in Arrival Heights, Lauder, Jungfraujoch, and Toronto,
the former two of which lie in the Southern Hemisphere, and the latter two in the Northern Hemisphere. After estimating the trend for each station, we linearly regress it on U.S. crude oil and
gas production from 2009 to 2015. Finally, we investigate whether the OLS assumptions hold
in our setting. Our results corroborate previous studies, showing that the ethane trend increased
from 2009 to 2015 after a long period of decline. We further find that the relation between U.S.
oil and gas production and the estimated trend is particularly strong in the Northern Hemisphere,
reaching an R2 of 0.91 in Jungfraujoch. We further find general evidence of serial correlation, heteroskedasticity, and multicollinearity in our OLS regression, while the assumption of stationarity
generally holds.

Keywords: non-parametric regression, bootstrap inference, ethane trends, linear regression

Grade: 8.0
