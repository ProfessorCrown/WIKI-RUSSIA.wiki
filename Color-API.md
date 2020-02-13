***
Эта библиотека предназначена для цветовых манипуляций. Он позволяет вам вытягивать и упаковывать цветовые каналы, конвертировать цветовую модель RGB в HSB и наоборот, выполнять Альфа-смешивание, генерировать переходы цвета и конвертировать цвет в 8-битный формат для палитры OpenComputers.
<table>
<thead>
<tr>
<th>Содержание</th>
</tr>
</thead>
<tbody>
<tr>
<td><h4>Канал цветов</h4></td>
</tr>
<tr>
<td>color.RGBToInteger</td>
</tr>
<tr>
<td>color.integerToRGB</td>
</tr>
<tr>
<td><h4>Смешивание цветов</td>
</tr>
<tr>
<td>color.blend</td>
</tr>
<tr>
<td>color.transition</td>
</tr>
<tr>
<td><h4>Преобразование цветовых моделей</td>
</tr>
<tr>
<td>color.RGBToHSB</td>
</tr>
<tr>
<td>color.HSBToRGB</td>
</tr>
<tr>
<td><h4>Сжатие цветов</td>
</tr>
<tr>
<td>color.to8Bit</td>
</tr>
<tr>
<td>color.to24Bit</td>
</tr>
</tbody>
</table>

***

# Канал цветов
### color.RGBToInteger(8-bit int red, 8-bit int green, 8-bit int blue): 24-bit int result
Пакует три цветовых канала и возвращает 24-битный цвет:
```lua
color.RGBToInteger(0xFF, 0x00, 0xFF)
```

```lua
> 0xFF00FF
```
### color.integerToRGB(24-bit int color): 8-bit int red, 8-bit int green, 8-bit int blue
Вытягивает три цветовых канала из 24-битного цвета:
```lua
color.integerToRGB(0xFF00FF)
```

```lua
> 255, 0, 255
```

***

# Смешивание цветов
### color.blend( 24-bit int firstColor, 24-bit int secondColor, float [0.0; 1.0] secondColorTransparency): 24-bit int result
Смешивает два цвета, учитывая прозрачность второго цвета. Например, если вы выполняете эту операцию на цветах `0xFF0000 (красный)` и `0x000000 (черный)` с `0,5` прозрачности второго, то результат будет `0x7F0000 (темно-красный)`:
```lua
color.blend(0xFF0000, 0x000000, 0.5)
```

```lua
> 0x7F0000
```
### color.transition( 24-bit int firstColor, 24-bit int secondColor, float [0.0; 1.0]]): 24-bit int transitionColor
Генерирует переходный цвет между первым и вторым цветами, основываясь на аргументе перехода, где значение `0.0` эквивалентно первому цвету, а `1.0`-второму цвету. Например, если выполнить эту операцию для цветов `0x000000 (черный)` и `0xFFFFFF (белый)` с положением перехода равным `0.5`, то результатом будет `0x7F7F7F (серый)`:
```lua
color.transition(0x000000, 0xFFFFFF, 0.5)
```

```lua
> 0x7F7F7F
```

***

# Преобразование цветовых моделей
### color.RGBToHSB(8-bit int red, 8-bit int green, 8-bit int blue): int [0; 360] hue, float [0.0; 1.0] saturation, float [0.0; 1.0] brightness
Преобразует три цветовых канала цветовой модели RGB в цветовую модель HSB и возвращает соответствующий результат:
```lua
color.RGBToHSB(0xFF, 0x00, 0x00)
```

```lua
> 360, 1.0, 1.0
```
Для удобства есть также способ `color.integerToHSB(24-bit int value): int [0; 360] hue, float [0.0; 1.0] saturation, float [0.0; 1.0] brightness`

### color.HSBToRGB(int [0; 360]* hue, float [0.0; 1.0] saturation, float [0.0; 1.0] brightness): 8-bit int red, 8-bit int green, 8-bit int blue
Преобразует параметры цветовой модели HSB в три цветовых канала модели RGB и возвращает соответствующий результат:
```lua
color.HSBToRGB(360, 1.0, 1.0)
```

```lua
> 0xFF, 0xFF, 0xFF
```

Для удобства есть также способ `color.HSBToInteger(int [0; 360]* hue, float [0.0; 1.0] saturation, float [0.0; 1.0] brightness): 24-bit int value`

***

# Сжатие цветов
### color.to8Bit(24-bit int value): 8-bit int value
Ищет палитру OpenComputers 256 цветов и возвращает индекс цвета, который наиболее точно соответствует заданному значению, используя тот же метод поиска, что и в gpu.setBackground (значение) do. Возвращаемый 8-битный результат очень полезен для записи в двоичный файл, что позволяет сэкономить дополнительное место на жестком диске. Обратите внимание, что метод довольно медленный, и не подходит для рисования графики на экране в режиме реального времени.

### color.to24Bit( 8-bit int value): 24-bit int value
Метод позволяет преобразовать 8-битный индекс, созданный color.to 8-битный метод для 24-битного значения цвета. Эта операция почти мгновенна по сравнению с предыдущим методом.