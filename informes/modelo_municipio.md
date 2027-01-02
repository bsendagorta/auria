# AURIA — Modelo mensual (municipio)
Generado: 2027-01-02 · datos desde 2023 · año de prueba: 2025

## Métricas en el año de prueba (menor = mejor)
| modelo   |   MAE |   desv_poisson |   total_real |   total_pred |
|:---------|------:|---------------:|-------------:|-------------:|
| ref      | 0.436 |          2.8   |         6269 |      6641.01 |
| glm      | 0.433 |          0.754 |         6269 |      6600.42 |
| gbm      | 0.391 |          0.663 |         6269 |      6204.56 |

**Mejor modelo: gbm.** Si no es claramente mejor que `ref`, las variables aún no aportan.

## Totales del año de prueba por familia
| familia                    |   real |    ref |    glm |    gbm |   MAE_ref |   MAE_gbm |
|:---------------------------|-------:|-------:|-------:|-------:|----------:|----------:|
| ABEJAS_AVISPAS             |    978 | 1082.5 | 1005   | 1071.2 |       0.6 |       0.6 |
| GAS_MMPP                   |    216 |  193   |  235.8 |  197.3 |       0.2 |       0.2 |
| INCENDIO_FORESTAL_EXTERIOR |    886 | 1003.5 |  804.8 |  882.6 |       0.7 |       0.6 |
| INCENDIO_INDUSTRIAL        |    108 |  110   |   98   |  116   |       0.1 |       0.1 |
| INCENDIO_URBANO            |    711 |  736.5 |  891.8 |  752.5 |       0.5 |       0.5 |
| METEO_ASISTENCIA           |    726 |  922   |  949.1 |  705   |       0.7 |       0.5 |
| OTRAS_ASISTENCIAS          |    143 |  166.5 |   87.7 |  163.9 |       0.2 |       0.2 |
| OTROS                      |      0 |    0   |    0   |    0.6 |       0   |       0   |
| RESCATE_SALVAMENTO         |   2056 | 1900.5 | 1857.8 | 1832.9 |       1   |       0.9 |
| TRAFICO                    |    445 |  526.5 |  670.4 |  482.4 |       0.5 |       0.4 |

## Qué variables mueven cada familia (GLM, coeficientes estandarizados)
Positivo = más salidas cuando la variable sube. exp(coef) ≈ multiplicador por cada desviación típica.

**RESCATE_SALVAMENTO**: mun_nivel +0.66, log_media_3m_prev +0.65, media_3m_prev -0.29, lluvia_total +0.22, dias_frio_5 +0.17, mes_sin -0.16

**INCENDIO_INDUSTRIAL**: mun_nivel +0.47, log_media_3m_prev +0.43, media_3m_prev -0.18, dias_lluvia_30 -0.14, dias_lluvia_10 -0.12, tmax_max -0.12

**INCENDIO_FORESTAL_EXTERIOR**: mun_nivel +0.56, log_media_3m_prev +0.40, racha_max +0.24, tmax_max -0.21, mes -0.20, dias_racha_60 -0.18

**INCENDIO_URBANO**: mun_nivel +0.63, log_media_3m_prev +0.50, dias_frio_5 +0.33, media_3m_prev -0.23, tmin_min +0.23, mes_cos +0.13

**TRAFICO**: dias_frio_5 -0.56, log_media_3m_prev +0.52, mes -0.44, dias_navidad +0.43, mun_nivel +0.40, dias_puente -0.37

**GAS_MMPP**: mun_nivel +0.81, log_media_3m_prev +0.46, media_3m_prev -0.35, dias_frio_5 +0.26, dias_mes +0.16, dias_racha_80 +0.12

**ABEJAS_AVISPAS**: log_media_3m_prev +0.66, mes_cos -0.57, tmax_media +0.47, mun_nivel +0.33, dias_viento_sur -0.23, media_3m_prev -0.23

**METEO_ASISTENCIA**: mun_nivel +0.65, log_media_3m_prev +0.39, dias_helada -0.35, dias_puente -0.34, mes_sin -0.34, tmax_media +0.30

**OTRAS_ASISTENCIAS**: mun_nivel +0.48, log_media_3m_prev +0.27, dias_navidad +0.23, idx_mes -0.20, dias_festivo -0.19, media_hist_mes -0.16