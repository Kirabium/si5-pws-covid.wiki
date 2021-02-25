# Covid Counter

### Worked on by Gregory Hoareau

On the top left of the main page is a counter that displayed total deaths and hospitalised in France.
These statistics from [coronavirusapi-france](https://coronavirusapi-france.now.sh/FranceLiveGlobalData) and update every hour.
This helps keep an eye on current affairs regarding the gravity of this pandemic. 

The call uses a simple get method using the [axios library](https://github.com/axios/axios):
```JavaScript
            axios.get(URL).then((data) => {
                //console.log('FROM SERVER', data.data.FranceGlobalLiveData);
                resolve({
                    death: data.data.FranceGlobalLiveData[0].deces,
                    hospital: data.data.FranceGlobalLiveData[0].hospitalises
                })
            })
```