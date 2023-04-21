# ExploreASL Style Guide

This style guide provides recommendations and best practices for writing clear, readable, and maintainable ExploreASL code. Following these guidelines can help improve code quality and make it easier to collaborate with others.

## Naming Conventions

### Variables

Variable and function names should be descriptive and indicate their purpose. Use camel case for variable names. Avoid using underscores in variable names.

```matlab
% Good
distanceTraveled
calculateSpeed

% Bad
dist_trav
calc_spd
```

Use char arrays instead of strings when possible.

```matlab
% Good
myVar = ‘Hello World’

% Bad
myVar = “Hello World” 
```

Booleans should be prefixed with the letter b for clarity.

```matlab
% Good
bTesting
bInputHandled
bIsProcessed
```


Constants should be written in uppercase with underscores separating words.

```matlab
SPEED_OF_LIGHT = 299792458; % meters per second
```

### Functions

Use snake case for function names. Starting with xASL_<type> refer to [here](https://github.com/ExploreASL/ExploreASL/blob/main/Functions/README.md) if you want to know what type your function would be.
Subfunctions can use sub instead of xASL to show that it’s a local function instead.

```matlab
% Good
xASL_im_Smooth3D
xASL_vis_VisualiseROI
sub_im_HandleInputParameters

% Bad
smooth3D
visualiseROI
xASL_vis_Handle_Input_Parameters
```

Do not ever re-use the names of built-in functions and variables, define unique new variables and function names
```matlab
% Good
currentPath
iFile
myConstantPi
function output = xASL_im_OpenTSV(input)

% Bad
Path
i 
NaN
Pi
function output = open(input)

```

### Function IO

In functions with variable input length make sure to ensure any length of optional variables is allowed:

```matlab
function [output] = myFun(input1, input2, … , inputn)
if nargin < n && isempty(inputn)
	inputn = standardValue;
end
```

### File Names

File names should be in lowercase with underscores separating words.

```matlab
my_script.m
helper_functions.m
```

## Formatting

### Indentation Depth

Use an indentation depth of one tab or four spaces for each level of code block. Code blocks include if/else statements, loops, and sub-function definitions. The primary function definition is allowed to start at indentation 0.

```matlab
% Good
if condition1
	% Code block 1
	if condition2
    		% Code block 2
    		...
	end
elseif condition3
	% Code block 3
	...
else
	% Code block 4
	...
end

% Good
for i = 1:n
	% Code block 1
	...
end

% Good
function output = myfunc(input)
	% Code block 1
	...
end

% Bad - inconsistent indentation
	for i = 1:n
	% Code block 1
		% Code block 2
end
```

Avoid excessive indentation depth, which can make code harder to read and understand. Consider refactoring code into smaller, more modular functions or using vectorization to simplify complex loops. Indentation should rarely exceed 3. 

```matlab
% Excessive indentation depth
for i = 1:n
	% Code block 1
	if condition1
	    	% Code block 2
    		for j = 1:m
        		% Code block 3
        		if condition2
            			% Code block 4
         		   	...
        		end
    		end
	end
end
```

### Line Length

Limit lines to a maximum of 80 characters where possible. Use continuation characters (\...) to break long lines. Or consider breaking up the function to smaller bytesized bits. Do not adjust variable length to accommodate this limit if it impact recognizability of variable names.

```matlab
% Good
result = a * b + c * d + ...
     	e * f + g * h;

% Bad
result = a * b + c * d + e * f + g * h;
```

### Braces

Braces should be on their own line and aligned with the control structure.

```matlab
% Good
if x > 0
	y = sqrt(x);
else
	y = -sqrt(abs(x));
end

% Bad
if x > 0 {
	y = sqrt(x);
} else {
	y = -sqrt(abs(x));
}
```

### Semi-Colons

Lines should always end with a semi-colon to suppress output. Use a print function if output is required.

```matlab
% Good
myVar = ‘Hello World’;
fprintf(myVar);

% Bad
myVar = ‘Hello World’
```

### Comma’s 

After every comma a space should be added

```matlab
% Good
output = function(input1, input2, input3, input4);

% Bad
output = function(input1,input2,input3,input4);
```

## Comments

### Function Comments

Named functions should include a header block immediately following the function signature that describes the function and its inputs and outputs. Without this block our documentation software doesn’t know what to do.

```matlab
function [output1,output2] = myfun(input1,input2)
% ------------------------------------------------------------------------------------------------------------------------------
% SHORT DESCRIPTION: Reads DICOM headers using DCMTK
%
% FORMAT: [output1,output2] = myfun(input1,input2)
%
% INPUT:
%     	input1  (char array) - <description> (REQUIRED)
%     	binput2 (bool) - <description> (OPTIONAL)
% OUTPUT:
%     	output1 (struct) - <description>
%  	output2 (int) - <description>
% -----------------------------------------------------------------------------------------------------------------------------------------------------
% DESCRIPTION:  <description>
%
% -----------------------------------------------------------------------------------------------------------------------------------------------------
% EXAMPLE:  	<example>
%
% -----------------------------------------------------------------------------------------------------------------------------------------------------
% Copyright 2015-2023 ExploreASL
```

### Inline Comments

Use inline comments sparingly to explain complex code or to provide additional context.

```matlab
% Bad
% Increment x by 1
x = x + 1;
```

### Code Sections

Use section headers to break code into logical sections.

```matlab
%% Load Data
data = load('data.mat');

%% Preprocess Data
data = preprocessData(data);

%% Train Model
model = trainModel(data);

%% Evaluate Model
results = evaluateModel(model, data);
```

## Function Design

### Inputs and Outputs

Functions should have well-defined inputs and outputs. Inputs should be listed first, followed by outputs.

```matlab
function [output1, output2] = myfun(input1, input2)
```

### Error Handling

Functions should handle errors gracefully and provide informative error messages. 

```matlab
function output = myfun(input)
% MYFUN does something with input.

if ~isnumeric(input)
	error('Input must be numeric.')
end

% Function body goes here

end
```

If you do a try - catch, you can add catch ME and fprintf(ME.message) to be able to retrace exactly what went wrong. Also, a catch should always provide a warning. Refer to the [Matlab documentation] (https://nl.mathworks.com/help/matlab/ref/mexception.html) what an error containts. Sometimes you get more information for printing the entire error stack with ``` ME.stack ```.

``` matlab
try 
	output = myFun(input);
catch ME
	warning(ME.message);
end
```

## Vectorization

Vectorization can often lead to faster and more efficient code. Whenever possible, use MATLAB's vectorized operations instead of for loops.

```matlab
% Non-vectorized
for i = 1:length(x)
	y(i) = x(i)^2;
end

% Vectorized
y = x.^2
```

### Backwards compatibility and misc.

Use ```regexp()``` instead of ```contains()``` for backwards compatibility.

If you have a lot of if statements containing only strings, consider using a JSON look-up table instead of hardcoding all options.

Instead of ```logical(ones())``` or ```logical(zeros())``` or ```zeros(,’logical’)``` or ```ones(,’logical’)```, use ```true()``` or ```false()```.
