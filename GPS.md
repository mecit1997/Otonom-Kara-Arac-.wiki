Neo 6M GPS modülü aracın sürekli olarak konum tespiti yapması için kullanılacaktır. Bu modül uydulardan elde ettiğin sinyalleri NMEA (National Marine Electronics Association) standartlarına göre işlemektedir. Bu çalışmada sadece GPS'ten elde edilecek enlem ve boylam bilgileri kullanılacağı için $GPGGA cümlesi seçilmiştir. $GPGGA,1235719,4807.038,N,01131.000,E,1,08,0.9,545.4,M,46.9,M,,*47 örnek satırı ele alınacak olursa; 4807.038 enlemi temsil eder 01131.000 boylamı temsil eder. fakat bu veriler ddmm.mm formatındadır. Harita üzerinde konum tespiti yapmak için GPS resminde bulunan örnek işlem yapılmalıdır. Daha sonra elde edilen veriler konum tespiti yapmak için kullanılabilir.
![31b289657fff96c87e30fdcc3467f9799e583976_1024_1024](https://user-images.githubusercontent.com/102324700/215074214-54bbffec-e22a-4dc7-a93e-30f0136249d1.jpeg)

GPGGA Cümlesi:
![Screenshot from 2023-01-27 14-23-04](https://user-images.githubusercontent.com/102324700/215075029-9960a3ff-5832-4b26-94f9-de1a46502f46.png)

Enlem Boylam Dönüşümü:
![Screenshot from 2023-01-27 14-23-33](https://user-images.githubusercontent.com/102324700/215075078-a0a484ef-9422-4e70-969f-3cd1270cc391.png)

Harita Üzerinde Konum Seçilmesi:
![Screenshot from 2023-01-27 14-23-20](https://user-images.githubusercontent.com/102324700/215075117-53cea5fe-9936-4bbe-802e-76c225008033.png)
