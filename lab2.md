## Комп'ютерні системи імітаційного моделювання
## СПм-24-2, Трегубенко Максим Андрійович
### Лабораторна робота №**2**. Редагування імітаційних моделей у середовищі NetLogo

<br>

### Варіант 3, модель у середовищі NetLogo:
[Virus](https://www.netlogoweb.org/launch#https://www.netlogoweb.org/assets/modelslib/Sample%20Models/Biology/Virus.nlogox)

<br>

### Внесені зміни у вихідну логіку моделі, за варіантом:

**Можливість регулювання тривалості імунітету.** 

Видалено глобальну змінну.
<pre>
 immunity-duration
</pre>

Видалено змінної immunity-duration, тепер це робить слайдер.
<pre>
;; This sets up basic constants of the model.
to setup-constants
  set lifespan 50 * 52      ;; 50 times 52 weeks = 50 years = 2600 weeks old
  set carrying-capacity 1000
  set chance-reproduce 1
;;remove var below
;;set immunity-duration 52
end</pre>

Налашутвання слайдера, який відповідає за тривалість імунітету:

![immunity-duration](immunity-duration.png)


**Вплив ступеня поширення захворювання на вірогідність появи нових агентів.**

Змінено процедуру update-global-variables: додано встановлення chance-reproduce в залежності від кількості інфікованих.
Чим більше інфікованих, тим менше шанс появи нових агентів. Шанс в межах від 0.5% (всі хворі) до 1% (всі здорові).
<pre>
to update-global-variables
  if count turtles > 0
    [ set %infected (count turtles with [ sick? ] / count turtles) * 100
      set %immune (count turtles with [ immune? ] / count turtles) * 100 
      set chance-reproduce 1 - (%infected / 200)  ]
end
</pre>


**Bплив віку на інфікування та результат захворювання.** 

Змінено процедуру **become-immune**. Якщо людині більше 44 років або менше 12 років, то набутий імунітет знижується до 60%.

<pre>
to become-immune ;; turtle procedure
  set sick? false
  set sick-time 0
  
  ifelse age > 44 * 52 or age < 12 * 52 
  [
    set remaining-immunity immunity-duration * 0.6
  ]
  [
    set remaining-immunity immunity-duration
  ]
end
</pre>

### Внесені зміни у вихідну логіку моделі, на власний розсуд:

**Рухливість хворих людей**

Додано показник **social-distancing**, що визначає шанс що людина може не рухатись з місця при наявності хвороби

Змінено процедуру **move**

<pre>
;; Turtles move about at random.
to move ;; turtle procedure
  if not (sick? and random-float 100 < social-distancing) [
    rt random 100
    lt random 100
    fd 1
  ]
end
</pre>

Додано слайдер для налаштування рухливості агентів

![social-distancing](social-distancing.png)

**Інкубаційний період**

Додано параметр інкубаційного періоду хвороби - кількість тижнів після зараження, коли людина є носієм хвороби, але не заразна 

Змінено процедуру **infect**
<pre>
;; If a turtle is sick, it infects other turtles on the same patch.
;; Immune turtles don't get sick.
to infect ;; turtle procedure
ask other turtles-here with [ not sick? and not immune? and not exposed? ]
    [ if random-float 100 < infectiousness
      [ get-exposed ] ]
end
</pre>

Додано процедуру **get-expossed**
<pre>
to get-exposed ;; turtle procedure
  set exposed? true
  set sick? false
  set incubation-time 0
end
</pre>


Додано слайдер для налаштування інкубаційного періоду хвороби
![incubation-duration](incubation-duration.png)

## Обчислювальні експерименти

### Вплив заразності на швидкість вимирання популяції
Досліджується залежність заразності від часу, за який популяція зменшиться на 50%.
Експерименти проводяться при 50-95 значеннях шансу одужати, з кроком 5, усього 10 симуляцій.  
Інші керуючі параметри мають значення за замовчуванням:
- **number-people**: 300
- **chance-recover**: 10%
- **duration**: 20
- **incubation-duration**: 5
- **social-distancing**: 50

| Заразність, % | Час на зменшенння популяції, тижні |
|----|-------|
| 50 | 59.94 |
| 55 | 58.46 | 
| 60 | 56.91 |
| 65 | 55.4  | 
| 70 | 54.25 | 
| 75 | 53.09 | 
| 80 | 52.31 | 
| 85 | 51.48 |
| 90 | 50.68 |
| 95 | 50.32 |

При додаванні інкубаційного періоду в 5 тижнів та зменшенні рухливості хворих агентів вполовину тенденція не змінилася, збільшення заразності зменшує час вимирання популяції. Під впливом інкубаційного періоду підвищилась смертність при меншій заразності, на що також впливає зниження іменунітету для старших та молодших агентів, але під впливом того що хворі агенти рухаються менше, при високій заразності час на вимирання популяції збільшився.

![plt](plt.png)
