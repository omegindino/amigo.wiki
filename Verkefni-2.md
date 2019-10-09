Vinnuflæðið sem við munum vinna eftir er `Gitflow` vinnuflæðið.

![Skýringarmynd af Gitflow](https://miro.medium.com/max/823/1*JuVr5mROemkMYdIAgmStLg.png)

Þessi mynd sýnir virkni Gitflow. Eitt `main` branch heldur utan um stable útgáfu appsins hverju sinni. `develop` branch-ið er uppfært þegar eiginleikar (`feature` eða `bugfix`) eru tilbúin. `feature` branch verða búin til þegar einhver vill prófa að bæta einhverju nýju við síðuna og ef það virkar vel verður það merge-að `develop` branchinu. Þegar tími er til kominn eru búin til `release` sem eru sameinuð við `master` branch-ið.