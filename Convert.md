# DateConverter Class
<b>to hijri:</b>
~~~java
DateModel hijri = DateConverter.GregorianToHijri(2018, 1, 1);
DateModel hijri = DateConverter.JalaliToHijri(1397, 1, 1);
~~~
<b> to jalali</b>
~~~java
DateModel jalali = DateConverter.HijriToJalali(1440, 1, 1);
DateModel jalali = DateConverter.GregorianToJalali(2018, 1, 1);
~~~
<b> to Gregorian</b>
~~~java
DateModel gregorian = DateConverter.HijriToGregorian(1440, 1, 1);
DateModel gregorian = DateConverter.JalaliToGregorian(1397, 1, 1);
~~~
# DateTime Instance
~~~java
JalaliDateTime jalaliDateTime = new JalaliDateTime(1397,1,1);
HijriDateTime hijriDateTime = jalaliDateTime.getHijriDateTime();
GregorianDateTime gregorianDateTime = jalaliDateTime.getGregorianDateTime();
~~~
