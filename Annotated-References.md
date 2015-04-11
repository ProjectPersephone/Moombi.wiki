### Remote Sensing of Irrigation

[Estimating actual irrigation application by remotely sensed evapotranspiration observations](http://www.futurewater.nl/wp-content/uploads/2011/05/corrected_proof.pdf), P. Droogers, W.W. Immerzeel, I.J. Lorite, in _Agricultural Water Management_ 2010

"The actual evapotranspiration was used as the basis for an optimization procedure using the physical based [SWAP model](http://www.swap.alterra.nl/) and the [parameter optimization tool PEST](http://www.pesthomepage.org/). To evaluate the proposed techniques two steps were taken. First, actual observed evapotranspiration from remote sensing was used to optimize two parameters of the SWAP model to determine irrigation applications. Second, a forward–backward approach was applied to test the minimum overpass return time of satellites and the required accuracy of remotely sensed actual evapotranspiration for accurate assessment of irrigation applications. Results indicate that **irrigation application amounts can be estimated reasonably accurately, providing data are available at an interval of 15 days or shorter and the accuracy of the signal is 90% or higher.**"

[Remote Sensing of Irrigated Agriculture: Opportunities and Challenges](http://www.mdpi.com/2072-4292/2/9/2274/pdf), Mutlu Ozdogan *, Yang Yang, George Allez and Chelsea Cervantes, _Remote Sensing_ 2010 

"... single date imagery, acquired at peak growing season, may suffice to identify irrigated lands, although to multi-date image data are necessary for improved classification and to distinguish different crop types. At local
scales, the mapping of irrigated lands with remote sensing is also strongly affected by the timing of image acquisition and the number of images used. At the regional and global scales, on the other hand, remote sensing has not been fully operational, as methods that work in one place and time are not necessarily transferable to other locations and periods. Thus, at larger scales, **more work is required to indentify the best spectral indices, best time periods, and best classification methods under different climatological and cultural environments.** Existing studies at regional scales also establish the fact that **both remote sensing and national statistical approaches require further refinement with a substantial investment of time and resources for ground-truthing. **An additional challenge in mapping irrigation across large areas occurs in fragmented landscapes with small irrigated and cultivated fields, where the spatial scale of observations is pitted against the need for high
frequency temporal acquisitions.**"

### Leaf Image Sampling and Processing

 
[Visual, semi-quantitative assessments allow accurate estimates of leafminer population densities: an example comparing image processing and visual evaluation of damage by the horsechestnut leafminer _Cameraria ohridella_ (Lep., Gracillariidae)](https://www.academia.edu/9178343/Visual_semi-quantitative_assessments_allow_accurate_estimates_of_leafminer_population_densities_an_example_comparing_image_processing_and_visual_evaluation_of_damage_by_the_horse_chestnut_leafminer_Cameraria_ohridella_Lep._Gracillariidae), M. Gilbert and J.-C. Gregoire, _Journal of Applied Entomology_, 2003

"... \[image processing\] tends to overestimate the damaged surface ... \[and\] is time consuming. It was estimated in this study, that each leaf required 4–5 min to be processed (picture taking, transfer and process) ... image processing presents no added value compared with visual assessments for estimating population density at the leaf level. The same results are obtained at the site level (i.e. when estimating several leaves collectively), although here image processing provides slightly better results." 

### Landslide Detection from Satellite Remote Sensing

[Automatic Detection of Landslides from SAR Images: Application to the 2011 Kii Landslides](http://www.eqh.dpri.kyoto-u.ac.jp/~masumi/etc/yamada2013apsar.pdf), Masumi Yamada, Manabu Hashimoto, Yo Fukushima, Yuki Matsushi, Masahiro Chigira

"The *[Kii Peninsula] landslides caused 56 fatalities and further 32 deaths due to flooding or other hazards* in the Kii peninsula [3,4] [...] This is the second largest natural disaster in 2011 after the Tohoku-Oki earthquake and tsunami. [....] We constructed *an automatic method to extract landslides from large images for quick detection after disasters* [6,7]."

"With a parameter set focusing on the completeness of detection, we achieved 98 % of detection from [landslide catalog](http://www.pwri.go.jp/team/volcano/deep_seated_landslides/deep_seated_landslides_Typhoon12_2011.pdf), but we have 50 times more false detection. With another parameter set focusing on the accuracy of
detection, we achieved *80 % of detection from the catalog, and the signal-to-noise ratio was 27 %.*"

*Data*: "[TerraSAR-X](https://en.wikipedia.org/wiki/TerraSAR-X) [...] an [active phased array](https://en.wikipedia.org/wiki/Active_electronically_scanned_array) [X-band](https://en.wikipedia.org/wiki/X_band) [SAR](https://en.wikipedia.org/wiki/Synthetic_aperture_radar) antenna (wavelength 31 mm). [....] descending tracks with the stripmap mode with [HH polarization](http://learningzone.rspsoc.org.uk/index.php/Learning-Materials/Radar-Imaging/Image-Interpretation-Polarisation). [...] about 0.9 ~ 1.4 m and 1.8 ~ 2.0 m resolutions in range and azimuth directions [...] only [coregistered](http://www.isprs.org/proceedings/XXXVII/congress/1_pdf/72.pdf) and [geocoded](https://en.wikipedia.org/wiki/Geocoding) intensity images. ASTER [Global Digital Elevation Model](https://en.wikipedia.org/wiki/Digital_elevation_model) (GDEM) [ver.2](https://lpdaacaster.cr.usgs.gov/GDEM/Summary_GDEM2_validation_report_final.pdf) were used for geocoding. [...] converted intensity images into [Sunraster](https://en.wikipedia.org/wiki/Sun_Raster) files." 

*Criteria*: "landslides with area of 1 ha or larger were extracted from aerial photos and the results of field surveys. 

*Method*: "Due to the steep topography and forest vegetation [..], the image pairs did not have enough coherence for interferometry. [...]. We composed a single image by assigning intensities of the pre-event image to a red channel and those of the post-event image to green and blue (cyan) [...and were] able to identify more than 20 large landslides [...] visually. For the automatic detection [...] suppress noise [...], identify signals, and classify landslides from other surface changes."

A. Suppress noise, mask [foreshortening zones](http://hosting.soonet.ca/eliris/remotesensing/bl130lec13.html)

1. *Noise*: "[bilateral filter](https://en.wikipedia.org/wiki/Bilateral_filter) [8](http://conferences.wcfia.harvard.edu/sites/projects.iq.harvard.edu/files/imagenesmedicas/files/tomasi1998kg.pdf)"
2. *Foreshortening*: "Pixels with intensity of outside of the measurement range ... were masked"

B. Identify signals

"The roughness change ... from forest to rock surface makes the [backscattering](https://en.wikipedia.org/wiki/Backscatter#Radar.2C_especially_weather_radar) generally larger. The change in the angle between the incidence direction of the wave and the ground surface also changes the intensity of the back-scattered wave."

C. Distinguish landslides from other events

"... deposits of debris flow, water level change of a river, and cutting of forest trees [etc.] change roughness of ground surface ..."

1. Histogrammed color distribution
2. "... removed the objects on which one color occupied a certain percent of pixels."

D. Optimizing the thresholds

Parameters

... for filter control:

+ "standard deviation of the bilateral filter”
+ "threshold of intensity for masking
+ "window size of the median filter."

... for signal identification:

+ "threshold for binarization"
+ "size of the morphological closing and opening"
+ "threshold for the area" 
+ "threshold of percentage of pixels with red or cyan"

"...  8 parameters ..." (including "certain percent" in C, above?)

"...  define the object as a landslide if the difference of the location is less than 0.7 km.

"320 trials" to identify optimal parameters.