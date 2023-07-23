# 1.use double integration to find region bounded by y=x^2 and y=2x+3
% Define the functions y = x^2 and y = 2x + 3
f1 = @(x) x.^2;
f2 = @(x) 2*x + 3;

% Define the integration limits
x_lower = -1;
x_upper = 3;

% Define the function for the integral with respect to y
y_integrand = @(y, x) f2(x) - f1(x);

% Calculate the area using double integral
area = integral2(y_integrand, x_lower, x_upper, f1, f2);

disp(['The area of the region bounded by the parabola y = x^2 and the line y = 2x + 3 is: ' num2str(area)]);# 