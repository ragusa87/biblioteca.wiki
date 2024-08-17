Not implemented


Empty serie infos

```
{
    "CurrentPageIndex": 0,
    "Filters": {
        "SubscriptionsAvailable": [
            "True",
            "False"
        ]
    },
    "ItemCount": 0,
    "Items": [],
    "ItemsPerPage": 100,
    "TotalItemCount": 0,
    "TotalPageCount": 0
}
```



Example:

```json


GET /v1/products/books/series/xxxxxx?ExcludeOwned=false&PageSize=100

{
    "CurrentPageIndex": 0,
    "Filters": {
        "SubscriptionsAvailable": [
            "True",
            "False"
        ]
    },
    "ItemCount": 0,
    "Items": [],
    "ItemsPerPage": 100,
    "TotalItemCount": 0,
    "TotalPageCount": 0
}

{
    "CurrentPageIndex": 0,
    "Filters": {
        "SubscriptionsAvailable": [
            "True",
            "False"
        ]
    },
    "ItemCount": 12,
    "Items": [
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Frank Herbert",
                        "Role": "Author"
                    },
                    {
                        "Name": "Gérard Klein",
                        "Role": "Author"
                    },
                    {
                        "Name": "Patrick Dusoulier"
                    }
                ],
                "Contributors": "Frank Herbert,Patrick Dusoulier,Gérard Klein",
                "CrossRevisionId": "46f4f048-9682-37c1-8a38-4aa0598b885a",
                "Description": "<p><strong>Le roman inédit de l'auteur de <em>Dune</em>.</strong><br />Après des décennies de désordres, un gouvernement mondial s'est imposé sur notre planète. Il tire – du moins officiellement – sa légitimité de l'opinion publique et fonde ses décisions sur des sondages quotidiens. Le Coordinateur assume l'autorité suprême sur les bureaux : Bur-Opp, le Bureau des Opinions, Bur-Cont, Bur-Psy, Bur-Trans et autres administrations , dont les dirigeants se livrent à d'incessantes luttes d'influ...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782221156445",
                "Id": "a31fa21a-858a-4171-bade-9e51c8891ce5",
                "ImageId": "353cf1a0-dfca-40d9-8838-9fd2a6fdfddb",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": false,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 15
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2014-09-18T04:00:00.0000000Z",
                "PublisherName": "Groupe Robert Laffont",
                "Rating": 4.444445,
                "RatingHistogram": {
                    "1": 0,
                    "2": 0,
                    "3": 2,
                    "4": 1,
                    "5": 0
                },
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB_SAMPLE",
                        "Platform": "Android",
                        "Size": 999078,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.OZEfpXP4dzXYhoPfaGT84A.IIq02h0xl4TGKbrEB25P7XSUWNfqefCzUSqK6GofuBZrRWWfdTHE3QiiZGfir4MTNmfGrU9lfhjW60HI1MeCm7BxwmPjnT8Y0kBcaGr7ehE7RaIxABZaSvXK9nFrpRzGCa-vgwopXVu5RHay_1DOUgR_t9-P30JavzpLTlSE8YFrxN0nbQK8JR-uY_qAMK0TjUJnZw36vbduITaFdR2oCipzUmRpXUPzNG7OKYntgiJmkK-ioxk8y6KZMMQI75hzp8tnBp2Svi4oU6DKnyACwpoJ71bfPKKBLs4Fmpuj88ix59zkKpKjQGbSBxxBJxzQrp2L13mZT-MdPMi1Qp3kRKrZxRIHDNLjRRj8knBjHccvp0JkmcjMdgXjRC0KX_XY6-g3eI2c_m2oYdtWF_Luj5qSq-tFEwpQEum2YwiKYVrg-chRpxSNfippjoqaeX_-8ksg1Bnr8FdNrLOs_tZQlVorRvnmtCy1BzBAoyfWD_kLa7pfLanyuMZqLxhqRMDFjvLvxsMqEVwGz_tdJE53PH3h2lms3UDzdEfUdGRpCGcuQ5bn5cRmFNlowFKJQBxngY4EuOOe3k6TqOr5ngb6ZQUK-g-wX3o2n97O-3XWXqpgDLb8ucQGIttDndZaqDhOF9IsDHumR-MzHjKvXGB-5g"
                    },
                    {
                        "DrmType": "None",
                        "Format": "EPUB_SAMPLE",
                        "Platform": "IPadV1",
                        "Size": 999508,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.RgGIoJlRAS1PTLGfidtZqw.VguI1UrnEuIi5cGpZUhEq6sfbYER83vjzc4I_a4LDTl1rJOBa67qkggo4Sz5_idUCq89R5_Nk9svCExH7BmIBfwOgTPTRPFX8ktrLH3slK4p7KblXGRD28xLXfP_m64FbWBezA-80gkMBy_HWdGRdEGSqIhoAfH6Z1Syq_LgodEFs9oHTysV-koRcD33zBHrZHx0KCmdJhX5O7inrn6H00RyxbIza6iUzs07QoxBk0G3D_15daYRbLnZ--PmMnghwFQ7hi4gZR9i-hr5kkd8Po7QMgDUqvGjHicScmPZyg9yzcSOcpIy5lSQbQV_S3lvrPlNaNuDjlrSNoAymuT8NY4JhOsSurqRacWxUM8MWkjfftZvTqnPJczfZZKCsUhUt3Z5GXXeOkkrW6EqKkFQa0vH6bOQANOZ9tQKznPEkaO79ULOKpu4QyFRDtABhGro0b0bF_PQsjxU7n13q6DH6PiQORNLxoJ7NbGylBHjZaqyRZHDWequNFJxspzZ2sYIRECjE3ll8XxGDS5atpazTlYZ_Raf9xdvafRBuQN4bcJ9PwlnbkghFqGp2H4LlIVRyRUVOF1wmxLHCm9I0CPlAnnCnKZ-j-cYMhDWzTpzHayzmMiHH9CzDYtaGprymUgz0jih14eRQwKUBXudQTYvDw"
                    },
                    {
                        "DrmType": "None",
                        "Format": "EPUB_SAMPLE",
                        "Platform": "IPhone",
                        "Size": 999442,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.vZeUPXZXFmbfxrevdp3w8g.W_XqFJy0FS_OGIULplZJaM0ZiuIn-wEYKelKUvmQsls7opwAcaqy4A22MiyRGUUxnbIT4SiRqF1BBMH-HfSy0PjDNBQ0f-qnhNnSsZeBkCpUdu_rpowaNc7-m1P4qFyq_q-HS4UCg-7b7oGX_I1rLAEIJaGvS5mB4NNAwAc63lsMbktSbu3djCvnfZnu_3G_MCXK4zg4J0PkSrlBavNB3Rc7LRWQLIZxUqs6fCVXAs0VgIbxrpKdJcuUWBrohbUQ10Uddqsxf6BCXwEL5QHnvXdUbcrGLj474eKk3RrlE6eWtovK8u42mAcQjLJSxQtqGt4l0suC8Q3Z_PuzWUvW7-Fl8cZJ4tQKT8AUS08p9ZBRVcNairSIsnRUZnTTK-1UixbId1gH90pKNInzKU3RUsU8YvuuvcB5ZMGlKGC-oAvoKxixG8BHGAEa_3QfljzFwUP6Sot4LTXfwHMVsLZf5xLNSUtqCv_J5ysF-8ZWwy5kTi5dEszOVh2wvVmxB3KMTnY9Z4xxzC5qoLc7f4a0iWgenLsXKIibvzXyeyXGThH_9IC_R1uSfbyaYLtOk_y_Gp-X462ScOkK62goQSpXT2L_4Kpg-trrigWEfKKDidvIRgPLI8kCDGq3eSdQklQZkUuqMEnJGef7K-sMesNImA"
                    },
                    {
                        "DrmType": "None",
                        "Format": "JPUB_SAMPLE",
                        "Platform": "Html5",
                        "Size": 825129,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.fBi-7JwCDDl_X0r1xeVyxQ.6ZjrOlQGu-kCi3EZ4Y4L_sVDB8UiBID28HXdASXkVhA9cq_b3ZJ8EK_2kWfI5554RK1itqTGcqAMvJZPpMm98LKNteX6L0PCbWOVW1u6YaTT0rpCRWvpavrwnb4oMzjy2MY0IOCtSqdkdaiCIsHGPIkJzOsw-SanMa3b6TZ8UQnvfhz61snTerUyN9lvTKbPbPYNQkHDq-lZR_UN14_L7tZShg4XgGI9BIOV2lWsYrO15sRNXC5cKI9w247cJXci_xgxSsDuUXnOJQJhDTnnbfJ94tOHS1GdfAlo3egyPSondxnpPLBewdVWaZG82FihKNx461wSsGcVJWKZNV64T6KgVGyydPzGZ_5Q3p3iZ_4jOchGRox6j6MxFNDZN-QZKDbGurjQZAJBYYOH6j4d8c2xrD-TM1ZC8RJVNyWylmMQkBF00M_J4RZvj_wM9Ldjwmwoypkub_ccYNcpw9dli_Htto0nn7WjJU_Xlty79uDymDJ5jvwXMqHpaYgqBTLqCcT_Bl1lzwh6MX122jMd7KvKYG0juO9fmA9lcFHj5Em0fOVRu89_iY7y3XzgWOd0l-skA-6zzJmpkG8wY_vw7JHUtv9eFS1GnQxW81LLRS15JOXYKPLyOvmuTGo9uZ5BaG5ziUTjXr4uOXo79-wGWg"
                    }
                ],
                "RelatedGroupId": "c89ab3bc-715a-34c3-0000-000000000000",
                "SeriesId": "e705cacc-b186-5855-860d-ee717bad03a9",
                "SeriesName": "Ailleurs et demain",
                "SeriesSlug": "ailleurs-et-demain",
                "Slug": "high-opp-2",
                "Title": "High-Opp",
                "TotalRating": 9,
                "WorkId": "46f4f048-9682-37c1-8a38-4aa0598b885a"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Frank Herbert",
                        "Role": "Author"
                    },
                    {
                        "Name": "Denis Villeneuve",
                        "Role": "Author"
                    },
                    {
                        "Name": "Pierre Bordage",
                        "Role": "Author"
                    },
                    {
                        "Name": "Gérard Klein",
                        "Role": "Author"
                    },
                    {
                        "Name": "Michel Demuth"
                    }
                ],
                "Contributors": "Frank Herbert,Michel Demuth,Denis Villeneuve,Pierre Bordage,Gérard Klein",
                "CrossRevisionId": "4fee1898-241f-3369-8223-75806957fe6e",
                "Description": "<p><strong>Le chef-d'œuvre absolu de la science-fiction, adapté au cinéma par Denis Villeneuve.<br />Traduction revue et corrigée.</strong><br />Il n'y a pas, dans tout l'Empire, de planète plus inhospitalière que Dune. Partout des sables à perte de vue. Une seule richesse : l'épice de longue vie, née du désert, et que tout l'univers convoite.<br />Quand Leto Atréides reçoit Dune en fief, il flaire le piège. Il aura besoin des guerriers Fremen qui, réfugiés au fond du désert, se sont adapt...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782221127483",
                "Id": "1ab4fe6a-575b-4f55-ba6e-1874ce90c848",
                "ImageId": "c2c0cd77-cfaa-463b-892c-1cb9fd26de62",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": false,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 14
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2020-09-24T04:00:00.0000000Z",
                "PublisherName": "Groupe Robert Laffont",
                "Rating": 4.577044,
                "RatingHistogram": {
                    "1": 10,
                    "2": 9,
                    "3": 33,
                    "4": 136,
                    "5": 0
                },
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 557659,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.U9d1ZGYpNyQuoSnh5Sqnig.pNIapLvJ3r_suvOf2sqpMHXtR10tn-HVHt_ZCyGzFsjZHlnnkRU_k1t1SXWFxI-VEfYL8XiaKFEp-X1xdYHzww613uTuyKlH_uv5cXlg7ZaxmtEVHom87ytTwxO0HyVqCSX3_0LCSY5Wa-itcDWglDkuvaK76kRj7p_2HEpu_bSpFBwLUOefxveSX6Hkz7qwV31qKGhjP4T3WvDTpMZzEnzkLQSAi8nHG-Kvtp_lAUtjhywZBUj3rlh_P4WMTbnpuJ0A8Av6CKoqOG_DeiR_M2dEfpywaUjyfcAFspyzpyGTsl5TvgiavYnv3nv5w1wOj-9Pw8USeteJWxRq_fIsZ-WDW4Mor802sRrvZMaIMUBkhJsQ5yo0z1-wShswKzQlfgpVx4ElVZkxTXMvgtxL5VzFT-s1V5xrj1s0u6skE5uOMC4fsBVpwdJysnhfZIlNIvyJ9Zkwz8u9kY0qBOXpyqHJ6pP0sm5CP4PXuFutN5aN7RdAuTjtLpA2i4DT6YVtdRAwiSzSPdYEdKmSeuzNos20ms5QzTnq4-3quoYV8oBeXESL1DP0Y5ecRTXZzfZG6bQCVjzJjvp1wLPLT4fNUjZXJjyvdipm31UiVvwfWDp3iREe_9nSG9Gy0HNx9SivXiX8SIZdyQC7m91nmRZyTQ"
                    }
                ],
                "RelatedGroupId": "c837903e-452d-3f1a-0000-000000000000",
                "SeriesId": "e705cacc-b186-5855-860d-ee717bad03a9",
                "SeriesName": "Ailleurs et demain",
                "SeriesNumber": "1",
                "SeriesNumberFloat": 1,
                "SeriesSlug": "ailleurs-et-demain",
                "Slug": "dune-tome-1-edition-collector-traduction-revue-et-corrigee",
                "Title": "Dune - Tome 1",
                "TotalRating": 636,
                "WorkId": "4fee1898-241f-3369-8223-75806957fe6e"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Isaac Asimov",
                        "Role": "Author"
                    },
                    {
                        "Name": "Jean Rosenthal"
                    }
                ],
                "Contributors": "Isaac Asimov,Jean Rosenthal",
                "CrossRevisionId": "7a4b4ee1-01f8-3a18-93aa-8aec9201f6a6",
                "Description": "<p>En ce début de treizième millénaire, l'Empire n'a jamais été aussi puissant, aussi étendu à travers toute la galaxie. Et c'est dans sa capitale, Trantor, que Hari Seldon invente la psychohistoire, une science nouvelle permettant de prédire l'avenir. Seldon prévoit l'effondrement de l'Empire d'ici cinq siècles, un effondrement qui sera suivi d'une période de ténèbres de trente mille ans, que l'on peut réduire à mille ans à condition de mener à terme son projet : la Fondation, chargée de ras...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782207170212",
                "Id": "45688552-b434-4ea4-b867-e573dd289ec5",
                "ImageId": "a831155f-3d19-462f-b52e-fba890c003d5",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": true,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 8
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2023-01-17T00:00:00.0000000Z",
                "PublisherName": "Denoël",
                "Rating": 4.4,
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 966852,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.AbeeYThvI5C7pnvXgWDyFg.DZSXf3BORAxXi9KCF7Q3iH0PfjFe5oMM_mLWB3ysATcea7YoJlWRaxSZRgQRPAe99SDHK1OktlWxbqSKumwHl1gRnfYlHsGt3tEKv3-eCu57UnItAuTGCW5u7Uzqi1eL4t8sT-wG_WIGc0yqqdXH_Hdbtr3WwGc7f_DICZi8IufSQSXWS47So9v5smZFif08eQoaWUjb7lO1-2ehwUOIc87XMej5dQmDluZ9e9v98zH-dwYqO1np6OLI8AGRYZuVzOjG7SsSlyItfz3FMJku-Ybr6UtEEXYFPakXDQLD5afQE1cLiT7qMlkihpzr6iBbUE--g1CFTKGef7q8LRJ8Yp0Mqw_VIjlZdGthTgLRmogzY-n7T4RFmxWIBfBcMtzuZE5gVvOy-ELDBhslUP7cPiWdpAkFw_UCoVRR-0iWUSYkwA79p1HZWDV4iK3DcP3mZ7sQA2VUXYvudWawaBMoel-oHns8wd3I2YMOUiWShZf3aD9_92tye0Kh9nN22lEP483ToE8LM_3Fd_QWPpYkRAw2nxKOiacczo5Pd_uxlB1ZmlYPdLDVugXd54pv7Lhxkz7C7-qKpXQrRHObyl5m2Nrl-NHOl1NZhoNwe_4pljwg7wH7CVYZqVSd8ne14fl8G3mUM1wUFLsL2PcZ_q1dpg"
                    }
                ],
                "RelatedGroupId": "1becb774-00e0-ed90-0000-000000000000",
                "SeriesId": "5220ab40-30fb-5923-953c-de0c2998731b",
                "SeriesName": "Le cycle de Fondation",
                "SeriesNumber": "1",
                "SeriesNumberFloat": 1,
                "SeriesSlug": "le-cycle-de-fondation",
                "Slug": "le-cycle-de-fondation-tome-1-fondation-2",
                "Title": "Le cycle de Fondation (Tome 1) - Fondation",
                "TotalRating": 40,
                "WorkId": "d72ea769-394d-3a68-8271-3f6d0abbdaf0"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Frank Herbert",
                        "Role": "Author"
                    },
                    {
                        "Name": "Laurent Genefort",
                        "Role": "Author"
                    },
                    {
                        "Name": "Nicolas Martin",
                        "Role": "Author"
                    },
                    {
                        "Name": "Michel Demuth"
                    }
                ],
                "Contributors": "Frank Herbert,Michel Demuth,Laurent Genefort,Nicolas Martin",
                "CrossRevisionId": "20882d75-9baf-3583-b3cd-5834b2d1c528",
                "Description": "<p><strong>Le chef-d'œuvre absolu de la science-fiction, adapté au cinéma par Denis Villeneuve.</strong><br />Paul Atréides a triomphé de ses ennemis. En douze ans de guerre sainte, ses Fremen ont conquis l'univers. II est devenu l'empereur Muad'Dib. Presque un dieu, puisqu'il voit l'avenir. Ses ennemis, il les connaît. II sait quand et comment ils frapperont. Ils vont essayer de lui reprendre l'épice qui donne la prescience et peut-être de percer le secret de son pouvoir. Il peut déjouer le...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782221139202",
                "Id": "ec86fb45-1ea3-497f-aa3f-3669149265f2",
                "ImageId": "85c9d050-d408-4dcf-9dc8-434fc0605b9f",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": false,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 15
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2020-09-24T04:00:00.0000000Z",
                "PublisherName": "Groupe Robert Laffont",
                "Rating": 4.240175,
                "RatingHistogram": {
                    "1": 1,
                    "2": 8,
                    "3": 37,
                    "4": 72,
                    "5": 0
                },
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 570065,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.0hehbOMXJQam3mSpS4JE2g.7FsAXPczDc3ULCcUokAn5Bm1r6MjpsOMSmW0bEJGBNKElyz0CWBOc7r9-ma7E15EjVENaTTRPtww7gDuPJJatkbZVQdSduEYYFnEUefYgAhP5sfwz4YHOmlnwXvALxSg5_j3pcwtpHcj6rPHXvbh9kwW_ysirDCYi_FAhhlrrOuajtDo8vKpIA1Jgi9Ku33a8vNH4Iky4K8upkDgDmfZtAt696KjURJ0kZMmkUg0Q3n_WxctBaeQMDS1Dw5FuBJKyg_VuIG-xVS3DQI7yXTyisj-u9bPIgpRmcg3AiX4deXR7CqTjwaVcNixAXA8GdN8JvrNPvNv0IawaMZ4Evfz1AreBkp5IL2fJ5ThS9H-1DRfW8zMQlZZQx1Z1m3ZFf0M1kdrjIJiPDz67feymU5djj7stKKVgLjUs3T5nXw95TjcF6-LS2qndSEzEhP0k7lCyr0WSst2KEsvRWDECz7KT6gxQ4mhHGG09C3VSQbm8Q_cF8ZOha6FdTYSlpexEblJpf4ek-utwuDWUQM2X3ViX7Nyc7BvHVDgYWTuyR9OR66PPurcEyrX0tSTHnFGQeyaAco8-UreR_T1v0dSZO5RxSvHQfb3YnWy2jpQxTPiGvD8X3l8RWSw_xQw-rHn1XHdlVIkAA1BwdCdxKN3M6x42w"
                    }
                ],
                "RelatedGroupId": "086af3ed-8dac-d432-0000-000000000000",
                "SeriesId": "e705cacc-b186-5855-860d-ee717bad03a9",
                "SeriesName": "Ailleurs et demain",
                "SeriesNumber": "2",
                "SeriesNumberFloat": 2,
                "SeriesSlug": "ailleurs-et-demain",
                "Slug": "dune-tome-2-le-messie-de-dune",
                "Title": "Dune - Tome 2 Le Messie de Dune",
                "TotalRating": 229,
                "WorkId": "20882d75-9baf-3583-b3cd-5834b2d1c528"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Isaac Asimov",
                        "Role": "Author"
                    },
                    {
                        "Name": "Jean Rosenthal"
                    }
                ],
                "Contributors": "Isaac Asimov,Jean Rosenthal",
                "CrossRevisionId": "83148211-e9b3-3e40-9cbe-45b86e4a8886",
                "Description": "<p>Tandis que les crises qui secouent l'Empire deviennent de plus en plus violentes et annoncent son effondrement, la Fondation créée par le psychohistorien Hari Seldon prospère, suscitant du même coup des visées annexionnistes. En tout premier lieu, celles de Bel Riose, jeune général qui voit dans les secrets détenus par la Fondation le moyen de se pousser sur le trône. Mais voilà qu'intervient un mystérieux conquérant aux pouvoirs paranormaux surnommé le Mulet...</p>",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782207170267",
                "Id": "91377613-b16e-44cd-9da3-94a638100d23",
                "ImageId": "e7cc6002-6d02-4cef-a8fe-b84fc6650f8e",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": true,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 9
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2023-01-17T00:00:00.0000000Z",
                "PublisherName": "Denoël",
                "Rating": 4.586207,
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 687002,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.sTminJ9CpCDi_U8pS9lNxg.sgSLkCk4xo7M05ZIEk8vTIUv41o1FAkR5yPwqpQMhGh3ZW7PkN-bPCaBOdFtF1CVBRtieWnA9THF9N8lzVI6vqIu3nCQHUncHAiXRJERfVc2U3BGuYYJrfLDV3JEtiGKszIYtDumRDf-bIZ3ZU0eAkF0j_q-T7avKbbDG6ZCc0EWt-l2g2RF2dmBGfkfZdhMBe4TurMcffP1qAw0scMHWqClOyuFFuhLGubddA7wJpOWu6kotO6-qP3vi79JMFzOfAxqUgjM17IzAefTXatGjmY0SsaKu7YA_iL-7f4Xa4JDoQqMmzKsZUt65yYhaI3avJFzMbGK5JzTywbMc2OFt3YzKZJ3AbshLG7FmIvNG2dHcD7QXXKPoayktulxeUlF6TA5gYAI7-HB4PTCjD0H_15xRsYc9_9Wi3llTAIvw98pIq5hF3s98LPUeOCfK6kPwNqDW6yCKAYyGyoEpzcBp4V1-FPJR7WXoPGaiff5iIl0-evDpisGqlMRt8pUYl37K58hCt038s8c82HCEAbV3SlYs7mKxr3N6WqJAEjvdJjBjg3A5KqJBRbKxaqxtTCj-Lx9e6nuUdVL1Gkrz8zM0njQHYJdL1Ts_8jnhD7sBvdmZ9vZkmZDbhlsx6STmAtRm7Eptpv9HfhMLrRgqQGzZA"
                    }
                ],
                "RelatedGroupId": "273f6cba-6f46-3a83-0000-000000000000",
                "SeriesId": "5220ab40-30fb-5923-953c-de0c2998731b",
                "SeriesName": "Le cycle de Fondation",
                "SeriesNumber": "2",
                "SeriesNumberFloat": 2,
                "SeriesSlug": "le-cycle-de-fondation",
                "Slug": "le-cycle-de-fondation-tome-2-fondation-et-empire-2",
                "Title": "Le cycle de Fondation (Tome 2) - Fondation et Empire",
                "TotalRating": 29,
                "WorkId": "e4ff3972-2c70-3f0d-b5ad-9fa5fbed438a"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Frank Herbert",
                        "Role": "Author"
                    },
                    {
                        "Name": "Michel Demuth"
                    }
                ],
                "Contributors": "Michel Demuth,Frank Herbert",
                "CrossRevisionId": "cbd9f911-6e3d-3f48-9b8e-8bda3a9efe42",
                "Description": "<p><strong>Le troisième volet de l'épopée la plus fascinante de toute la science-fiction moderne.<br />Une édition collector avec préface de Sylvie Denis, postface de Natacha Vas-Deyres et traduction révisée.</strong><br />Sur Dune, le temps de l'accomplissement des anciennes prophéties est venu. La transformation écologique s'accélère : le désert devient jardin, menaçant les vers des sables et la précieuse Épice.<br />L'héritage de Paul Muad'Dib est un empire conquis, mais ébranlé par le ...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782221127506",
                "Id": "b9e879ff-2b85-4193-93bf-9496882c58f8",
                "ImageId": "4b1350f7-6a63-4a8f-be93-8e333b1bfd30",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": false,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 15
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2020-09-24T04:00:00.0000000Z",
                "PublisherName": "Groupe Robert Laffont",
                "Rating": 4.393701,
                "RatingHistogram": {
                    "1": 3,
                    "2": 3,
                    "3": 6,
                    "4": 44,
                    "5": 0
                },
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 1224237,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.IujG6CZbvMVGICkRrACvig.by2FkVlGbkGhw6oMqrIjiIcUfdFJDcfp64IYyiOcPnRWAYgW8VQwaKmwtkjlLHI9SwZWxOMDYfSjdVgeIoNUGXPy6KdaxnZSpHW_tWvGw7ZOLgR3RXovzAnhBCWj6G_0O8WaNoVngr6EnXNXrqP39qVPWWk_ilDmOrpAk_yJ_2Vj0MJjMIWQULv_EabGF5pEPEBDHpLN310TNRX2mIgUQukGKWXBBYLp2eX1Hx67eG1LZfmofWiIEb6guPSoCyYNwPXc3ZRqNj-CkvH9POsPAHBS4iTKxyEfEtJpcGLYScDBn7NwCiIfB319VjXCak0APNd_EladjL2cgSWXretfXI-CAJKiU57ZEmVb6tlEuoPupVub4exoyiNw8EVrw2FHNRjXgnUYXMeSySUTu25MQQIZjOdmu0invWbgyGRKRtojkjjw_J5Sn4TWCOXNzYa09k78PMbSWdxaztb0TQWsHXkGaM6w0WdUFetCZYuYfVLqpj6Ob1eQIw82ERMUdzBoGymGUHsxhDjdYldtUBmgJPxVSiAKVhIQaKekdQPoMn07fs4xg4yWzt_DOW-BH7ACWTnQ-jN3D8jKYuOHt04hdzKxSu6l8VuwLsis3cN5TMOyMwcT8AyEWgfutd0PDjmUaF8UPmsi63PJ6VCvJOS2mw"
                    }
                ],
                "RelatedGroupId": "107c4008-9d45-ea25-0000-000000000000",
                "SeriesId": "e705cacc-b186-5855-860d-ee717bad03a9",
                "SeriesName": "Ailleurs et demain",
                "SeriesNumber": "3",
                "SeriesNumberFloat": 3,
                "SeriesSlug": "ailleurs-et-demain",
                "Slug": "dune-tome-3-les-enfants-de-dune",
                "Title": "Dune - Tome 3 Les Enfants de Dune",
                "TotalRating": 127,
                "WorkId": "cbd9f911-6e3d-3f48-9b8e-8bda3a9efe42"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Isaac Asimov",
                        "Role": "Author"
                    },
                    {
                        "Name": "Pierre Billon"
                    }
                ],
                "Contributors": "Isaac Asimov,Pierre Billon",
                "CrossRevisionId": "a74b4a5d-cca0-3c64-9733-56ece2fdcc6c",
                "Description": "<p>Trois cents ans se sont écoulés depuis que le psychohistorien, Hari Seldon, prévoyant la chute de l'Empire, a établi la Fondation destinée à servir de point de départ à un Second Empire. Mais cette Fondation est désormais aux mains du Mulet, un mutant qui a le pouvoir d'entrer dans les esprits et de les manipuler. Et déjà une nouvelle légende prend forme : il existerait une autre Fondation, consacrée aux sciences mentales, qui de façon occulte continuerait de veiller au grain...</p>",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782207170304",
                "Id": "05b1024d-d031-4868-a513-e70a7173939d",
                "ImageId": "36c6c26a-ee53-4cea-b9d6-259cc420128d",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": true,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 9
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2023-01-17T00:00:00.0000000Z",
                "PublisherName": "Denoël",
                "Rating": 4.75,
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 1251660,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.pDwz7ZfnhlfJICzrIEFMng.HYQVrLT5ndddtRgtANklknEHennGIyJ_r_PwevbA09rRCj2AG_yHQeFjOsKjhI5hGC5LJe_laSDlenRll0-mkPY4OddBlz8tZCbjIe7s9dZn2b07EW0ImxhOMdT1Nmq3ZEQSK91B9AImlHQAg5pFFQ39J3dOwo4fwXjeHM8cgktr66Z5GlJaKXkJhdFP8Qv-Mu9icza9GLzJs1BlltSeGAxaN2HHlVeAf3u2t7CgWM1lwOWmoPvIQGXTBCfLYMI8ZIQvzPczFIdKwKYHTZ0HSfAGyYiUmB7cWxFrPQBeGkDN0lFAEmXGigWIm4yywEmikQdUfqBjnVeY4aMYALE9shSEoXMUm5nFlI8zfTHXURwzlGn5NAirwC4v73BSY1BfxGU2Ims_seLl220zPaEz-31_u9Ijs2oUwo_Kprk20bZGe_OXavwpbuV9tIiH6sYtiA_Z5sZb4oUMyS8_fHf5kQlRixTWkFnlWoMISxdJXMoHTJfbwSBR-ggHPAdk4agEe1Q1U8YDfvY1N3sXPxStsGqLMWNNIO9oBWxru3Antisb_CVeDVFfD-a2URAV_JVgjV2FnYkh0-6GDCKxxR7plgzeeDH1mzRB2M5cybDERuDSf69BybDmNVrkupPMpU-w4gJ1Xjkm7wrOnzAbCy-nlg"
                    }
                ],
                "RelatedGroupId": "ce6abdd7-74ae-87eb-0000-000000000000",
                "SeriesId": "5220ab40-30fb-5923-953c-de0c2998731b",
                "SeriesName": "Le cycle de Fondation",
                "SeriesNumber": "3",
                "SeriesNumberFloat": 3,
                "SeriesSlug": "le-cycle-de-fondation",
                "Slug": "le-cycle-de-fondation-tome-3-seconde-fondation-3",
                "Title": "Le cycle de Fondation (Tome 3) - Seconde Fondation",
                "TotalRating": 24,
                "WorkId": "32d95885-d218-4a93-92aa-a887756c510c"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Frank Herbert",
                        "Role": "Author"
                    },
                    {
                        "Name": "Irène Langlet",
                        "Role": "Author"
                    },
                    {
                        "Name": "Serge Lehman",
                        "Role": "Author"
                    },
                    {
                        "Name": "Guy Abadia"
                    }
                ],
                "Contributors": "Guy Abadia,Frank Herbert,Irène Langlet,Serge Lehman",
                "CrossRevisionId": "7de5e082-dac5-3ce8-bd73-f2beea576495",
                "Description": "<p><strong>Le quatrième tome du chef-d'œuvre absolu de la science-fiction, adapté au cinéma par Denis Villeneuve.<br />Édition du cinquantenaire, traduction revue et corrigée.</strong><br />Plusieurs millénaires se sont écoulés sur Arrakis.<br />Leto Atréides, fils de l'Empereur Paul-Muad'Dib, a consenti à une terrible métamorphose pour rester en vie. C'est d'une main de fer qu'il dirige son empire .<br />Siona, une Atréides elle aussi, fomente une rébellion pour mettre fin à sa tyrannie,...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782221127513",
                "Id": "67509d27-aee0-4312-9c13-cffc68700721",
                "ImageId": "f874135d-fc46-431f-90f1-a29dd3b06800",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": false,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 15
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2020-09-24T04:00:00.0000000Z",
                "PublisherName": "Groupe Robert Laffont",
                "Rating": 4.376812,
                "RatingHistogram": {
                    "1": 0,
                    "2": 1,
                    "3": 12,
                    "4": 16,
                    "5": 0
                },
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 1024987,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.nHZtgpPv-fS6-Bl5P8dPcg.F2-bMi4aW0fFp4sMN4A_Hx_xFhCxbTGll5qRLUBT4UmWYnJxCjz7QwxStspkHzAWnp9iG06wl2YONGaeBMYQ_JJrV10wy9cF3utCQujFXRaYorepwE17d_T58wb0-ie8yCbG7TdUPXu7tF8frXR-PFQUg3fqyuDp5GOGmMMo8ENDgwdIZMIxX6vASqMvqDUIwZB1wvMF1dHSw7bNrXeDbBoaEZf7uGu5AdHCfXut2dKOkyxXgXpOXnYN8mge9qL8b3xfmei27pltf4KqlU4PMDlqnVrC_sKJ3UvNRgF5J8wcVR4qpFQOAFyQ76I_0VuEZUWJ9znuG5TYkS9DatSTRE0GgBMkyX3pIZnYWYOqoAmWGzpbLJySiXbaWhFtA-_-Ja8K5MQGFFLksvF5iPNfQ67PaNGECEC3OMANmfC6iACy8oyskAC7lskbt_f9u0n7e_tdYoR93vtfPDTBOrGa_0Mg0HSKUj_1E1Kqft6K6A6SQhFDigiLdzQylnyqb-WfBN0RQTbVacHF-0Jbh1mTzVeIaWaGRaPro-ylFCjougfB2Ne_Z65SIfKseD3sFDR4IwAHJrknA5ijJtZ3_BbJiKaPzTuo6NonJvcsAUMWw1KpSAf7qN1RGiiAIoAfEh3xzGTDuRfCAaTFkKmx8UmXUg"
                    }
                ],
                "RelatedGroupId": "403d9c64-3abc-e422-0000-000000000000",
                "SeriesId": "e705cacc-b186-5855-860d-ee717bad03a9",
                "SeriesName": "Ailleurs et demain",
                "SeriesNumber": "4",
                "SeriesNumberFloat": 4,
                "SeriesSlug": "ailleurs-et-demain",
                "Slug": "dune-tome-4-l-empereur-dieu-de-dune",
                "Title": "Dune - Tome 4 L'Empereur-Dieu de Dune",
                "TotalRating": 69,
                "WorkId": "7de5e082-dac5-3ce8-bd73-f2beea576495"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Isaac Asimov",
                        "Role": "Author"
                    },
                    {
                        "Name": "Jean Bonnefoy"
                    }
                ],
                "Contributors": "Isaac Asimov,Jean Bonnefoy",
                "CrossRevisionId": "daef1c63-a633-3eda-9129-839858e6ab3e",
                "Description": "<p>Sachant l'Empire galactique sur le point de s'effondrer, le psycho-historien Hari Seldon a créé deux Fondations, l'une officielle, l'autre secrète, qui manipulent l'évolution de l'Humanité. En 498, après leur établissement, la foudre, tout à coup, menace. Quelqu'un fausse les cartes du jeu. Est-ce la Seconde Fondation, que la Première croyait avoir éliminée, est-ce une troisième force, qui œuvrerait dans l'ombre et dont nul ne saurait rien ? Commence alors une course-poursuite au terme de ...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782207170342",
                "Id": "4f3f43bb-fd3d-4b9b-a663-abfb03cbda63",
                "ImageId": "5dab2355-f9c9-448c-a868-abd4077df9e7",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": true,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 10
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2023-01-17T00:00:00.0000000Z",
                "PublisherName": "Denoël",
                "Rating": 4.541667,
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 1133210,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.cdkkMU2uOzTFX-AIY5oKnQ.78BRHSQuo7msbJLl8QkMTofvH_xRr-vONBxSocFRqGPfDHx-WvgmKI5PBe9tp1wp27JRvs-BiYOBsp9IF1_ZAhAqoEinsN65JHdwwNYiRiKkdQCRmYwACk61qvTAPTrL2NUduvj3otwV3IJBPnBxeDrUDZVMhWR8DDoILgZAg2uju2LFUGerp_3Fwlv6LIkGSSI-PDymg5fRDbiM0RJMelyNXDS_AUXAHvJ5PbLswfAy5oPmOc-WxOskmJSiqmLoJubQ_oMeWZeRquGXApe2WcRQTHEVffPxgQ_7X2OwwqIDYMgphbcpTc65mLVmJ4J7i_FU1QFkq3pfMlIsls_w-vTsEZRVn-aHurGvAo02DxfiSZYp7PeqSw87x3exIBMnLex30iq78ds2A2RPGK0TJXteGKh1NPqL1d0Q8W7Er5td-kabqZY59gtiR7i_NZ36m98uDaGIpB-e8dPEG8pErneQjvUvsd6EXcob6xT35FSNEGev7e4N71BC4lmfz0l4GUQ5TC8RIpuzHnzQY3riMaSdOdYR4LbXhXZ2O_pUBFhREpy-YZNu0bVvoF7kv6qWv9ikNOUpHvmwIvC7vXSE6cfdI8rCVg9vWmaCBCmvcEs--HuVdMQKI6DzuZ0BpZYb_G0VmlTTGWTU0-HM2mmOKw"
                    }
                ],
                "RelatedGroupId": "f5f8e4b8-d424-e6d8-0000-000000000000",
                "SeriesId": "5220ab40-30fb-5923-953c-de0c2998731b",
                "SeriesName": "Le cycle de Fondation",
                "SeriesNumber": "4",
                "SeriesNumberFloat": 4,
                "SeriesSlug": "le-cycle-de-fondation",
                "Slug": "le-cycle-de-fondation-tome-4-fondation-foudroyee-2",
                "Title": "Le cycle de Fondation (Tome 4) - Fondation foudroyée",
                "TotalRating": 24,
                "WorkId": "2c44b9c8-d01b-3b8a-af56-dbfdbcad36ff"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Frank Herbert",
                        "Role": "Author"
                    },
                    {
                        "Name": "Guy Abadia"
                    }
                ],
                "Contributors": "Frank Herbert,Guy Abadia",
                "CrossRevisionId": "962defdc-0acb-3ff7-acd8-0c6412b422e5",
                "Description": "<p><strong>Le chef-d'œuvre absolu de la science-fiction, adapté au cinéma par Denis Villeneuve.</strong><br />Leto II, le Tyran, l'Empereur-Dieu, est mort depuis des milliers d'années, mais son souvenir est dans toutes les mémoires. Sa disparition a entraîné la Grande Famine et la Dispersion de l'humanité à travers les univers. Pourtant ces désordres ont assuré la survie de l'humanité conformément aux plans du Tyran; et ses Prêtres en tirent argument pour justifier leurs ambitions. Mais la R...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782221127520",
                "Id": "9040f29e-1c0c-40d1-aac2-44284166fd21",
                "ImageId": "05166981-1cd6-4423-8869-2b7c4f0f78a5",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": false,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 15
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2020-09-24T04:00:00.0000000Z",
                "PublisherName": "Groupe Robert Laffont",
                "Rating": 4.576923,
                "RatingHistogram": {
                    "1": 0,
                    "2": 1,
                    "3": 2,
                    "4": 15,
                    "5": 0
                },
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 1369333,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.2__yHtanfrsX8C62_2uxmg.W1jqNnqtmDX-Hb96_n0zbgomYHQShN7iZAuFA9vv7RK08gJezXMc1ltVPd7o0hBGedHLUDBhxyGTeuHYtvyLxXWlwh1bycRaoBni1MEfU5b4AWZq_-5f_7ok8qeNAnqnHC8uePKJdQAC2fVR8G93BiYQxssEYkmmj1tgVqWDzYF9QO_aUeenJVT9pi2Oo0jRpVyp4ftKiLZeuU1rIBYDiBykpr6yEcMXEPzOpQr2k4xX74EiY4chasrMjqHz2XVHwpbDf3x2bKO2jVJ4veDm2FKTUmXu4d-olXKimlo8iqc6WI9G2zplzHxuj6MHrRRee6dkf8aFZf0Jm8KwvuYK6pQVXcFfBkI42RCIaQDeBLgurLDgz1cmMw1rrxWgsWhiOzl_E8HryAGQuCpzIZhyinkxzBdidz-UuJps-joLjNGivOvmV0Qcby8frwNZiMV4BtqNriK0MJXLmRnvzIy6s8H3-geefkrqCIkjmpusTXiEzZkSL84GIhdFGyFEt_mKguckh0lLSnfca4D9aXScVH5s21lrf-qLUJ-yl5BtC1mwm5nYmNMPxAOz7h1P5MvA8n3gaF0ZckwqPDY__ulA07N2GaeUNr380Wz3I_iepC6wAV2iqQ2aWqJJS0yfRfnzc3vzgLTtB88ibEjyV5gwLg"
                    }
                ],
                "RelatedGroupId": "dcc66188-4f3c-578e-0000-000000000000",
                "SeriesId": "e705cacc-b186-5855-860d-ee717bad03a9",
                "SeriesName": "Ailleurs et demain",
                "SeriesNumber": "5",
                "SeriesNumberFloat": 5,
                "SeriesSlug": "ailleurs-et-demain",
                "Slug": "dune-tome-5-les-heretiques-de-dune",
                "Title": "Dune - Tome 5 Les Hérétiques de Dune",
                "TotalRating": 52,
                "WorkId": "962defdc-0acb-3ff7-acd8-0c6412b422e5"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Isaac Asimov",
                        "Role": "Author"
                    },
                    {
                        "Name": "Jean Bonnefoy"
                    }
                ],
                "Contributors": "Isaac Asimov,Jean Bonnefoy",
                "CrossRevisionId": "daa4497b-7f54-3fdf-aedd-edb5a56bed7e",
                "Description": "<p>Mission surhumaine pour Golan Trevize : choisir le meilleur avenir pour l'humanité. Un avenir qui ne reconduira pas les erreurs de l'Empire galactique, entre le matérialisme de la Première Fondation et le mentalisme de la Seconde. Un avenir qui a pour modèle Gaïa, la planète pensante, et pour nom Galaxia. Trevize a choisi, mais il voudrait savoir pourquoi. Et la réponse à ses interrogations se trouve sur la Terre. Mais où la trouver, cette planète des origines, mystérieusement disparue de ...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782207170380",
                "Id": "f20dcf24-b6fd-4185-8536-44e07b8007e3",
                "ImageId": "404a3361-ac0a-450f-83c7-480a1c613fef",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": true,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 10
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2023-01-17T00:00:00.0000000Z",
                "PublisherName": "Denoël",
                "Rating": 4.777778,
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 952620,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.aRib4qmy_0otscTHN2x2Ng.G-3pXJfncykrfOd_DLsEyKrvkOgBPJDHIIh7G6hybvlSrjGzjNif5FXN_O_scL9pGDMyVYlxdMdk2YV9f6vGeGFEmAygdw-EbfrN8md-UbJ8it8632qCjOeq3gG2fqTWLMvn2iR7Xc7CaLtqIYgXPJ3-3w-jKwipLA2tU7juCGOBqHrl6MLFzomT8WRDuRJPDbZ33oTSuBcQRzbx9du1TYOhBVqugc106TLTPBLLPHX2Bf0PZaf6SiLnZpi0omsgt0g0wj8_99riV-NzYKfyvaGVwVyGKIA0H5-9_UxHdzpIZtAxwX-EyrNVl9zfRX0M_H658vx1Kr3o35H_jUFnCUU7SBggr2YporybFSyctsxy9UgkkiGg2k58hqqBY4jibDeToGO6D43HBPVZKQvrVbjQJkXEgbbiUyw2TpW30FOeUlgMkodyJBI5U9E6jTfzPaiwMBPb6zkqQualpAGkK2N3Si1xxK5aYZrhDupF-oP3ygzBL2fUfZhDxddmLRmZ-hyjPH_I0YuSn_vvZ-yJ950_Rv8KXFdZ69kv-pAZmgOb7gfmK1VZ2c8VJfr8CMmG839SyXp9YxJsYLau0OHD4aoouGXXJz8EiWdt6fQSJNxtkA0jiyDUg_iSb8nXaHUz4e6NTkWAQr5Qhp_ve1L4iQ"
                    }
                ],
                "RelatedGroupId": "7f21bc82-dee3-15c7-0000-000000000000",
                "SeriesId": "5220ab40-30fb-5923-953c-de0c2998731b",
                "SeriesName": "Le cycle de Fondation",
                "SeriesNumber": "5",
                "SeriesNumberFloat": 5,
                "SeriesSlug": "le-cycle-de-fondation",
                "Slug": "le-cycle-de-fondation-tome-5-terre-et-fondation-2",
                "Title": "Le cycle de Fondation (Tome 5) - Terre et Fondation",
                "TotalRating": 18,
                "WorkId": "daa4497b-7f54-3fdf-aedd-edb5a56bed7e"
            }
        },
        {
            "Book": {
                "AgeVerificationRequired": false,
                "ContributorRoles": [
                    {
                        "Name": "Frank Herbert",
                        "Role": "Author"
                    },
                    {
                        "Name": "Guy Abadia"
                    }
                ],
                "Contributors": "Frank Herbert,Guy Abadia",
                "CrossRevisionId": "f2486a18-b824-3f74-a23a-169a6ca624b8",
                "Description": "<p><strong>Le chef-d'œuvre absolu de la science-fiction, adapté au cinéma par Denis Villeneuve.</strong><br />Dune est détruite, vitrifiée, atomisée. Sur tout l'Empire déferlent les hordes furieuses des Honorées Matriarches, massacrant tout sur leur passage. Le Bene Gesserit reste la seule force organisée. Mais la solution n'est peut-être pas dans le pouvoir des armes. Darwi Odrade, la Mère Supérieure, propose de négocier. La Très Honorée Matriarche accepte : elle s'attend à une capitulation...",
                "EligibleForKoboLoveDiscount": false,
                "HasPreview": true,
                "ISBN": "9782221127537",
                "Id": "7c198ca6-eeab-45b6-85b9-002f4c8204c6",
                "ImageId": "bc4edf21-20c9-4344-ad1d-e36d213b1e73",
                "IsContentSharingEnabled": true,
                "IsFree": false,
                "IsInternetArchive": false,
                "IsPreOrder": false,
                "IsRecommendation": false,
                "Language": "fr",
                "Locale": {
                    "CountryCode": "",
                    "LanguageCode": "fre",
                    "ScriptCode": ""
                },
                "Price": {
                    "Currency": "CHF",
                    "Price": 15
                },
                "PromoCodeAllowed": false,
                "PublicationDate": "2020-09-24T04:00:00.0000000Z",
                "PublisherName": "Groupe Robert Laffont",
                "Rating": 4.391304,
                "RatingHistogram": {
                    "1": 1,
                    "2": 0,
                    "3": 4,
                    "4": 16,
                    "5": 0
                },
                "RedirectPreviewUrls": [
                    {
                        "DrmType": "None",
                        "Format": "EPUB3_SAMPLE",
                        "Platform": "Generic",
                        "Size": 1443335,
                        "Url": "https://storedownloads.kobo.com/download?downloadToken=eyJ0eXAiOjIsInZlciI6bnVsbCwicHR5cCI6IlByZXZpZXdEb3dubG9hZFRva2VuIn0.sf04eZHEmaW3h99apkuTxQ.UkjAcHKZ0npEy1a6aIqdvxCdvk4ffUNt17IYEtKArhb2bn7RB51oaZk9s3VOLGjqnHcndmrU5tbWGqylDxJKg2yzBXmo0fXlLWL0UpvAZN-LPApCDfaMvaS7ig9TeKACt3T_iKBu0KGAY7DybsE7Xv_ADoSwlGzzZ5mhWlM6YPxsxvpUjQwWufb35jV43Ycy_aCSClaADnJu2K-JNd2lplpYqrHxggh6hOu2LXp8Bmrdr8632KngqUtIYKDI8Hr8OV1zBURhpwni60qXPwwdQl2g5304g8YIatdOPazvvlP7bQK2Q4ayFq6dpfQZ4uvrMS2NnsBMPVPLrG3CrJXIFroOs6VwkOdX3v7YGGN0Km6mqx2fNSC87TtQ5OhC1jqwGY28PC-9mz4Y7LAUEj7M3p_Y6dOj0WqJ0487-sw1Act134SxE_dzpOkfTdnVkm8iGFaX5-r83yf9zaCDSwOnAQdl7-WfcET7JhNxZjfqaKREM0J6vi2zxEl0r84bBpLxeZxRGD6ozbZYjnm0eIan0IsZwurXKI9HGWBicnhpmdogwxZOCJoTu999ouOH8rRsPEBOq4h-dDmEgkEbZL769bf4hf7DN6F3kFzs21ig6vBDyIhVdCIyRkTTziJxv0LqAkEIP4yFnMZ0D6p29c89uA"
                    }
                ],
                "SeriesId": "e705cacc-b186-5855-860d-ee717bad03a9",
                "SeriesName": "Ailleurs et demain",
                "SeriesNumber": "6",
                "SeriesNumberFloat": 6,
                "SeriesSlug": "ailleurs-et-demain",
                "Slug": "dune-tome-6-la-maison-des-meres",
                "Title": "Dune - Tome 6 La Maison des mères",
                "TotalRating": 46,
                "WorkId": "f2486a18-b824-3f74-a23a-169a6ca624b8"
            }
        }
    ],
    "ItemsPerPage": 100,
    "TotalItemCount": 12,
    "TotalPageCount": 1
}


```