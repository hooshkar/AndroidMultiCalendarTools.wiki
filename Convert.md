# to hijri
~~~java
DateModel hijri = DateConverter.GregorianToHijri(2018, 1, 1);
DateModel hijri = DateConverter.JalaliToHijri(1397, 1, 1);
~~~
# to jalali
~~~java
DateModel jalali = DateConverter.HijriToJalali(1440, 1, 1);
DateModel jalali = DateConverter.GregorianToJalali(2018, 1, 1);
~~~
# to Gregorian
~~~java
DateModel gregorian = DateConverter.HijriToGregorian(1440, 1, 1);
DateModel gregorian = DateConverter.JalaliToGregorian(1397, 1, 1);
~~~