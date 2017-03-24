## Demo
- [HerokuApp](http://cv-services.herokuapp.com/demo)

## REST API Specification
### Grayscale
*Request*
```
POST /gray

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### Threshold
*Request*
```
POST /threshold

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### Blur
*Request*
```
POST /blur

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
--
Content-Disposition: form-data; name="size";
```
*Response*
```
Content-Type: image/jpeg
```
### Canny edges
*Request*
```
POST /edges

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### Fourier
*Request*
```
POST /fourier

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### Harris
*Request*
```
POST /harris

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### SIFT
*Request*
```
POST /sift

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### SURF
*Request*
```
POST /surf

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### ORB
*Request*
```
POST /orb

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### Face detection
*Request*
```
POST /face

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### Denoise
*Request*
```
POST /denoise

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```
### Inpaint
*Request*
```
POST /inpaint

--
Content-Disposition: form-data; name="img";
Content-Type: image/jpeg
--
Content-Disposition: form-data; name="img2";
Content-Type: image/jpeg
```
*Response*
```
Content-Type: image/jpeg
```