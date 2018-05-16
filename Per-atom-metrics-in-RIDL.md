[Return home](https://github.com/charliebury/RIDL/wiki)

In **RIDL**, each *F<sub>obs,n</sub> - F<sub>obs,1</sub>* Fourier difference map is sampled in the localised region around each atom, and several metrics are computed to indicator the extent of radiation damage to individual atoms in the structure. Please refer to the output file ```RIDL-metric/summaryFile.html``` for a full definition of all metrics output in the current version of **RIDL**.

![DlossMethodPic](https://github.com/charliebury/RIDL/blob/master/images/DlossMethodPic.png)

## Indicators of radiation damage

For a given atom, let ![f1] be the set of density map voxel values assigned to the atom. The ![f2] metric is defined as:

![f3]

where ![f4] is the density map at voxel ![f5]. This metric provides a worst case scenario for the electron density lost by an atom, and provides a useful indicator to screen for potential damage sites.

The ![f6] metric is defined as:

![f7]

where ![f8] is the value of the calculated electron density at voxel ![f9], as derived from the input coordinate model. It provides a weighted version of the ![f2] metric, where voxels contributing more to the electron density of the atom are up-weighted, and noisy background in the vicinity of each atom should be suppressed. 

## Quantifying the magnitude of electron density loss

Whereas the ![f2] and ![f6] metrics provide useful indicators for potential damage sites, they do note provide a suitable description of the overall magnitude of electron density lost at an atomic site. It is non-trivial to define such metrics, since metrics that require any averaging or integration of voxel values inside a specified search radius are particularly sensitive to the search radius used, due to the inclusion/exclusion of voxels as the search radius is varied. A possible solution is to apply a voxel-weighting scheme (similarly as for ![f6] above), in which each voxel is weighted by how much of atom's electron density contributed to that voxel. The ![f10] metric is defined as:

![f11]

as a weighted-average over all voxels ![f12] in the vicinity of the atom that are in ![f1] and for which ![f13].

## The ![f14]-normalisation scheme

It is anticipated that even for non-radiation sensitive atoms, the above metrics will increase with dose, due mainly to the inevitable increase in density map noise as a result of the diminishing diffraction data quality with increasing dose. As such, the metric values are insufficient alone to distinguish whether an atom has experienced significant electron density loss, without reference to the rest of the structure. This is particularly relevant if comparing damage between independent crystals. A normalisation scheme can be constructed in which metric values are compared relative to the reference set of ![f14] atoms of the protein backbone. The normalised version of the ![f10] metric is:

![f15]

where ![f16] and ![f17] represent the average and standard deviation of ![f10] values attained by the set of ![f14] atoms. The ![f14]-normalised versions of the ![f2] and ![f6] metrics are defined similarly.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=V_{\text{atom}}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=D_{\text{loss}}(\text{atom})
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=D_{\text{loss}}(\text{atom})=\max_{v\in{V}_{\text{atom}}}\[-\rho_{\Delta}(v)\]
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_{\Delta}(v)
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=v\in{V}_{\text{atom}}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=D_{\text{loss}}^{\rho}(\text{atom})
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=D_{\text{loss}}^{\rho}(\text{atom})=\frac{\max_{v\in{V}_{\text{atom}}}{-\rho_{\Delta}(v)\cdot\rho_{\text{\text{calc}}}(v)}}{\max_{v\in{V}_{\text{atom}}}{\rho_{\text{\text{calc}}}(v)}}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_{\text{calc}}(v)
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=v
[f10]: http://chart.apis.google.com/chart?cht=tx&chl=D_{\text{neg}}(\text{atom})
[f11]: http://chart.apis.google.com/chart?cht=tx&chl=D_{\text{neg}}(\text{atom})=\frac{\sum_{v\in{V}^{-}_{\text{atom}}}{-\rho_{\Delta}(v)\cdot\rho_{\text{\text{calc}}}(v)}}{\sum_{v\in{V}^{-}_{\text{atom}}}{\rho_{\text{\text{calc}}}(v)}}
[f12]: http://chart.apis.google.com/chart?cht=tx&chl={V}^{-}_{\text{atom}}
[f13]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_{\Delta}(v)<0
[f14]: http://chart.apis.google.com/chart?cht=tx&chl=C_\alpha
[f15]: http://chart.apis.google.com/chart?cht=tx&chl=C_\alpha\text{-normalised}\{D}_{neg}(\text{atom})=\frac{\{D}_{neg}(\text{atom})-\langle\{D}_{neg}(\text{a})\rangle_{a\in\{C}_\alpha}}{\sigma_{a\in\{C}_\alpha}\[\{D}_{neg}(\text{a})\]}
[f16]: http://chart.apis.google.com/chart?cht=tx&chl=\langle\{D}_{neg}(\text{a})\rangle_{a\in\{C}_\alpha}
[f17]: http://chart.apis.google.com/chart?cht=tx&chl=\sigma_{a\in\{C}_\alpha}\[\{D}_{neg}(\text{a})\]