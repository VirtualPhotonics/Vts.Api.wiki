# Spectral Endpoint

`/api/v1/spectral`

## Spectral Endpoint Parmeters

### __Spectral Properties__

|Property|Type|Values|Required|
|---|---|---|:---:|
|SpectralPlotType|string|musp|yes
|||mua|
|PlotName|string|`Any<string>`|yes
|TissueType|string|`Any<string>`|yes
|AbsorberConcentration*|array|`Array<Object>`|yes
|BloodConcentration*|array|`Object`|yes
|ScattererType|string|PowerLaw|yes
|||Intralipid|
|||Mie|
|PowerLawScatterer*|array|`Object`|yes if scatterer type is PowerLaw
|IntralipidScatterer*|array|`Object`|yes if scatterer type is Intralipid
|MieScatterer*|array|`Object`|yes if scatterer type is Mie
|XAxis*|array|`Object`|yes

_*Objects defined in detail below_

### __Absorber concentration object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|label|string|Hb|yes
|||HbO2|
|||H2O|
|||Fat|
|||Melanin|
|value|double|`Any<double>`|yes
|units|string|`Any<string>`|yes

### __Blood concentration object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|totalHb|double|`Any<double>`|yes
|bloodVolume|double|`Any<double>`|yes
|stO2|double|`Any<double>`|yes

### __Power Law scatterer object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|a|double|`Any<double>`|yes
|b|double|`Any<double>`|yes

### __Intralipid scatterer object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|VolumeFraction|double|`Any<double>`|yes

### __Mie Scatterer object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|ParticleRadius|double|`Any<double>`|yes
|ParticleRefractiveIndex|double|`Any<double>`|yes
|MediumRefractiveIndex|double|`Any<double>`|yes
|VolumeFraction|double|`Any<double>`|yes

### __X-Axis object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|Axis|string|`Any<string>`|yes
|AxisRange*|double|`Object`|yes

_*Object defined in detail below_

### __AxisRange object__

|Property|Type|Values|Required|
|---|---|---|:---:|
|Start|double|`Any<double>`|yes
|Stop|double|`Any<double>`|yes
|Count|double|`Any<double>`|yes

## Sample Payload
```json
{
    "spectralPlotType": "musp",
    "plotName": "μs'",
    "tissueType": "Skin",
    "absorberConcentration": [
        {
            "label": "Hb",
            "value": 28.4,
            "units": "μM"
        },
        {
            "label": "HbO2",
            "value": 22.4,
            "units": "μM"
        },
        {
            "label": "H2O",
            "value": 0.7,
            "units": "vol. frac."
        },
        {
            "label": "Fat",
            "value": 0,
            "units": "vol. frac."
        },
        {
            "label": "Melanin",
            "value": 0.0051,
            "units": "vol. frac."
        }
    ],
    "bloodConcentration": {
        "totalHb": 50.8,
        "bloodVolume": 0.021844,
        "stO2": 0.4409448818897638
    },
    "scatteringType": "PowerLaw",
    "powerLawScatterer": {
        "a": 1.2,
        "b": 1.42
    },
    "intralipidScatterer": {
        "volumeFraction": 0.01
    },
    "mieScatterer": {
        "particleRadius": 0.5,
        "particleRefractiveIndex": 1.4,
        "mediumRefractiveIndex": 1,
        "volumeFraction": 0.01
    },
    "xAxis": {
    	"axis": "wavelength",
    	"axisRange": {
        	"start": 650,
        	"stop": 1000,
        	"count": 8
    	}
    }
}
```
## Sample Result

```json
{
    "id": "SpectralMusp",
    "plotList": [
        {
            "label": "Skin μs'",
            "data": [
                [
                    650.0,
                    2.2123013258570863
                ],
                [
                    700.0,
                    1.9913244640761809
                ],
                [
                    750.0,
                    1.8054865273011322
                ],
                [
                    800.0,
                    1.6473787686682118
                ],
                [
                    850.0,
                    1.5114938050444233
                ],
                [
                    900.0,
                    1.3936601517386393
                ],
                [
                    950.0,
                    1.290665574863872
                ],
                [
                    1000.0,
                    1.2
                ]
            ]
        }
    ]
}
```