# Forward Solver Endpoint

`/api/v1/forward`

## Forward Solver Parameters

### __Forward Solver Properties__

|Property|Type|Values|Required|Description
|---|---|---|:---:|---|
|ForwardSolverType|string|PointSourceSDA|yes|
|||DistributedPointSourceSDA||
|||DistributedGaussianSourceSDA||
|||DeltaPOne||
|||MonteCarlo||
|||Nurbs||
|||TwoLayerSDA||
|SolutionDomain|string|ROfRho|yes|
|||ROfFx||
|||ROfRhoAndTime||
|||ROfFxAndTime||
|||ROfRhoAndFt||
|||ROfFxAndFt||
|XAxis*|object|`Object`|yes|
|IndependentAxis*|object|`Object`|yes|required when 2 axes are present
|SecondIndependentAxis*|object|`Object`|no|
|WavelengthOpticalPropertyList*|array|`Array<OpticalProperties>`|no|
|OpticalProperties*|object|`Object`|yes|not required when using wavelength
|ModelAnalysis|string|R|yes|reflectance forward analysis type
|||dRdMua||derivative of reflectance (R) with respect to absorption coefficient (mua)
|||dRdMusp||derivative of reflectance (R) with respect to reduced scattering coefficient (musp)
|||dRdG||derivative of reflectance (R) with respect to anisotropy coefficient (g)
|||dRdN||derivative of reflectance (R) with respect to refractive index (n)

_*Objects defined in detail below_

### __X-Axis object__

|Property|Type|Values|Required
|---|---|---|:---:|
|Axis|string|`Any<string>`|yes
|AxisRange*|double|`Object`|yes

### __Independent Axis object__

|Property|Type|Values|Required|Description
|---|---|---|:---:|---|
|Axis|string|`Any<string>`|yes|
|AxisValue|double|`Any<double>`|yes|only required if range is not specified
|AxisRange*|object|`Object`|yes|only required if value is not specified

### __Second Independent Axis object__

|Property|Type|Values|Required
|---|---|---|:---:|
|Axis|string|`Any<string>`|yes
|AxisValue|double|`Any<double>`|yes

### __Optical Properties object__

|Property|Type|Values|Required|Description
|---|---|---|:---:|---|
|mua|string|`Any<string>`|yes|
|musp|double|`Any<double>`|yes|
|g|double|`Object`|yes|
|n|double|`Object`|yes|

_*Object defined in detail below_

### __AxisRange object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|Start|double|`Any<double>`|yes
|Stop|double|`Any<double>`|yes
|Count|double|`Any<double>`|yes

## Sample Payload
## Sample Result
