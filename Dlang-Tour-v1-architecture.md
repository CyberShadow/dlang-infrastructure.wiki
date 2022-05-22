[![](https://mermaid.ink/img/pako:eNqVVdtq4zAQ_ZXB0H2qG9K0LyEEgp29QOiWxN0-OH1QrEkiakteWW5aSv99R77FTmPKCizsmaMzR6MZ-d2JFEdn7GxjdYj2TBtYLNcSaDwMw0DlGh4y1E-V6TrkMZO7K6V3tb30ZPlmp1m6B64SJmRWWu3wh6HO5VW5Tqinluc6NBTgqqFs-0bhqRkl_xRtBeEK9Usj0I67UO6EfG2T-aGvomfUwBkmSrZdnhfywudGKklVhhDFotlWJ5jvQYWFCtsisoMLjZERSsJy0fU0HDPimKVpLCJWACMlDeXLoM5OyDrLAlpmc1XjOxtuD38RhC9igy4fwySPp5NYTJfzVQCz-1-QFamaDMhm7d81kVFWwRdowGCSxsxgBoxMM7mLc6ZhWKIHRHUmYutIzsr25hBGSqOLrxgdtWc94r358Agf84T34q67OHeDhvWCRydgKXZ7E7_14m9a-JhHvbjbLq5PxJdJ8qskcY27Lw_Y84dHdF-0U2PX0oH01OljAOEjMxGVnjqcFfMYWCGFWK314GDB5gz2k6DjV8dFfOC6EO0xes6g7Nd9voHJRg-msFUa8pQX9em6ilq61cOLwK7U-DfHzFD9gsQD2GPJix4rGZrEQkoPMtpateIzoed1bLXO-l600f6ITBirZUo3HHyjy6y-Iq3XowanXZg9wjKXsMmNaYTQCwN765JERj2HULKM6iqp-CzPzyC4hx_zAAYF5q4CjBrf_W_q7QFLxeBl2IbclZyLoCa9uKjzlKXsIDNobrI6LXYBdSDFpv4q5lEx3xTzrZ39YSXAbxH9N4Nz6SSo6TfB6b_zbhnXDmUqwbUzpleOW5bHZu2s5QdBy1Ofc2GUdsZbFmd46bDcqNWbjJyx0TnWIF8wqt6kQn38A0nv6Tk)](https://mermaid.live/edit#pako:eNqVVdtq4zAQ_ZXB0H2qG9K0LyEEgp29QOiWxN0-OH1QrEkiakteWW5aSv99R77FTmPKCizsmaMzR6MZ-d2JFEdn7GxjdYj2TBtYLNcSaDwMw0DlGh4y1E-V6TrkMZO7K6V3tb30ZPlmp1m6B64SJmRWWu3wh6HO5VW5Tqinluc6NBTgqqFs-0bhqRkl_xRtBeEK9Usj0I67UO6EfG2T-aGvomfUwBkmSrZdnhfywudGKklVhhDFotlWJ5jvQYWFCtsisoMLjZERSsJy0fU0HDPimKVpLCJWACMlDeXLoM5OyDrLAlpmc1XjOxtuD38RhC9igy4fwySPp5NYTJfzVQCz-1-QFamaDMhm7d81kVFWwRdowGCSxsxgBoxMM7mLc6ZhWKIHRHUmYutIzsr25hBGSqOLrxgdtWc94r358Agf84T34q67OHeDhvWCRydgKXZ7E7_14m9a-JhHvbjbLq5PxJdJ8qskcY27Lw_Y84dHdF-0U2PX0oH01OljAOEjMxGVnjqcFfMYWCGFWK314GDB5gz2k6DjV8dFfOC6EO0xes6g7Nd9voHJRg-msFUa8pQX9em6ilq61cOLwK7U-DfHzFD9gsQD2GPJix4rGZrEQkoPMtpateIzoed1bLXO-l600f6ITBirZUo3HHyjy6y-Iq3XowanXZg9wjKXsMmNaYTQCwN765JERj2HULKM6iqp-CzPzyC4hx_zAAYF5q4CjBrf_W_q7QFLxeBl2IbclZyLoCa9uKjzlKXsIDNobrI6LXYBdSDFpv4q5lEx3xTzrZ39YSXAbxH9N4Nz6SSo6TfB6b_zbhnXDmUqwbUzpleOW5bHZu2s5QdBy1Ofc2GUdsZbFmd46bDcqNWbjJyx0TnWIF8wqt6kQn38A0nv6Tk)

```mermaid
flowchart LR
    U1[Tour User]
    U2[dlang.org User]

    subgraph domains
        D1[run.dlang.io]
        D2[tour.dlang.org]
        D3[dlang.org]
    end

    subgraph S [Server]
        N[nginx]
        DD[Docker daemon]
        DCC[docker-compose cli]

        subgraph DC [docker compose]
            direction RL
            subgraph AC [Application containters]
                subgraph TC [tour container]
                    DLT[vibe-d: <ul><li>REST API server</li><li>Frontend Diet templates and Angluar 1</li></ul>]
                end

                subgraph CE [core-exec containers]
                    CE1[core-exec:dmd]
                    CE2[core-exec:dmd-beta]
                    CE3[core-exec:dmd-nightly]
                    CE4[core-exec:ldc]
                    CE5[core-exec:ldc-beta]
                end

                subgraph CD [core-dreg container]
                    CD1[core-dreg]
                end
                
            end
        
            subgraph WT [Watch Tower]
                WT1[containrrr/watchtower]
            end
            
        end
        WT1 -- checks Dockerhub <br/> for updates --o DD
        DLT -- requests a new execution <br/> container per each request --o DD
        DCC --o DD
    end
   
    U1 -- Visits --> D1 & D2
    U2 -- Clicks the Run button <br/> on a code example  --> D3

    D1 & D2 -- HTTP GET / --> N
    D3 -- HTTP POST /api/v1 --> N
    N --> DLT

    %% DLT -- spawns docker container --> CE1 & CE2 & CE3 & CE4 & CE5 & CD1
    DD -- spawns container --> CE1 & CE2 & CE3 & CE4 & CE5 & CD1
```