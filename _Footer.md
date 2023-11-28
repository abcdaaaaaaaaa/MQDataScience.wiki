![MQ2-graph-from-the-datasheet](https://github.com/abcdaaaaaaaaa/MQSpaceData.h/assets/108553778/40e275fc-f5f8-4f58-8cd1-bb8cf4080943)

ppm = pow(10, ((log10(ratio)-b)/m));
ratio = RS / R0 
RS = ((Rload/(analogRead(pin)*(1/ADC_RESULATION)))-(_Rload))
Rload = kΩ
R0 = kalibre edilen değerdir
1) loga(b) = x -> a^x=b, x benim sonucumu verir: log10(100) = 2 -> 10^2=100 
2) pow(a,b) = a^b -> pow(2,3) = 2^3 = 2x2x2 = 8
3) log(y) = m*log(x) + b 
Şimdi yukarıdaki denkleme göre bizden grafiğin eğiminden en orta (x,y) noktası istenmektedir
AverageY ve x/2 noktalarımız her zaman bize en orta noktayı verecektir
log(AverageY) = m*log(x/2) + b
-b = m*log(x/2) – log(AverageY)
b = log10(AverageY) - m*log(x/2)
m = slope of the line
b = intersection point
Artık Son denklemimizi bu şekilde belirleyebiliriz:
m = log10(y/y0) / log10(x/x0)
b = log10(AverageY) - m * log10((x+x0)/2)
