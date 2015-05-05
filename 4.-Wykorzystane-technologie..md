# W naszym projekcie wykorzystujemy następujące technologie:

## Bluetooth

Do komunikacji za pośrednictwem Bluetooth użyto paczki android.bluetooth dla API level: 15.
Na tym poziomie mamy możliwość m.in. zestawienia połączenia, skanowania w celu znalezienia 
innych urządzeń oraz transferu danych.
Na obecnym etapie prac nad projektem wykorzystujemy klasy BluetoothAdapter oraz BluetootDevice.

## WebSocket
WebSocket jest technologią zapewniającą dwukierunkowy kanał komunikacji za pośrednictwem jednego gniazda TCP. Stworzono ją do komunikacji przeglądarki internetowej z serwerem internetowym, ale równie dobrze może zostać użyta w innych aplikacjach typu klient lub serwer.

## JSON

JSON, JavaScript Object Notation jest formatem tekstowym JSON jest jednym z nieformalnych sposobów przekazywania danych do aplikacji. Tekst jest kodowany za pomocą UTF-8, który jest w JSON domyślny. Komunikat JSON jest literałem obiektu języka Javascript, który w tym języku jest tablicą asocjacyjną. Wszystkie dane są zmiennymi (nie stanowią kodu wykonywalnego), a nazwy składników (właściwości) obiektów są otoczone cudzysłowami. Wartości mogą być typu string (napis otoczony cudzysłowem), number (liczba typu double), stanowić jedną ze stałych: false, null true lub być tablicą złożoną z takich elementów lub obiektem. Obiekty i tablice mogą być dowolnie zagnieżdżane. 