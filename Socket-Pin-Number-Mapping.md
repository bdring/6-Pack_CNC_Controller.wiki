### Stepper Motor Pin mapping 1-6 Right to Left

Note: On early versions 123456 is labeled XYZABC, but axis letters may be assigned to any socket .

```C++
// Motor Socket #1 (Left End)
Disable           I2SO(0)
Direction         I2SO(1)
Step              I2SO(2)
MS3               I2SO(3)

// Motor Socket #2 
Disable           I2SO(7)
Direction         I2SO(4)
Step              I2SO(5)
CS/MS3            I2SO(6)

// Motor Socket #3
Disable           I2SO(8)
Direction         I2SO(9)
Step              I2SO(11)
CS/MS3            I2SO(10)

// Motor Socket #4
Disable           I2SO(12)
Direction         I2SO(13)
Step              I2SO(15)
CS/MS3            I2SO(14)

// Motor Socket #5
Disable           I2SO(16)
Direction         I2SO(17)
Step              I2SO(18)
CS/MS3            I2SO(19)

// Motor Socket #6
Disable           I2SO(20)
Direction         I2SO(21)
Step              I2SO(23)
CS/MS3            I2SO(22)
```


### CNC I/O Module Pin Mapping

Here is a view of the board for reference.

<img src="https://user-images.githubusercontent.com/189677/91324893-30e36980-e788-11ea-90de-1b97227ff426.png" width="900">

Here is a module

<img src="https://user-images.githubusercontent.com/189677/91325133-7142e780-e788-11ea-8bf5-f95a1b2462aa.png" width="300">

```C++
// Socket #1
// #1 GPIO_NUM_33 (Sg1)
// #2 GPIO_NUM_32 (Sg2)
// #3 GPIO_NUM_35 (Sg3) (input only)
// #4 GPIO_NUM_34 (Sg4) (input only)
// #5 GPIO_NUM_14
// #6 GPIO_NUM_13
// #7 GPIO_NUM_15
// #8 GPIO_NUM_12

// Socket #2
// #1 GPIO_NUM_2
// #2 GPIO_NUM_25
// #3 GPIO_NUM_39 (Sg5) (input only)
// #4 GPIO_NUM_36 (Sg6) (input only)
// #5 GPIO_NUM_14
// #6 GPIO_NUM_13
// #7 GPIO_NUM_15
// #8 GPIO_NUM_12

// Socket #3
// #1 GPIO_NUM_26
// #2 GPIO_NUM_4
// #3 GPIO_NUM_16
// #4 GPIO_NUM_27
// #5 GPIO_NUM_14
// #6 GPIO_NUM_13
// #7 GPIO_NUM_15
// #8 GPIO_NUM_12

// Socket #4
// #1 GPIO_NUM_14
// #2 GPIO_NUM_13
// #3 GPIO_NUM_15
// #4 GPIO_NUM_12
// #5 GPIO_NUM_14
// #6 GPIO_NUM_13
// #7 GPIO_NUM_15
// #8 GPIO_NUM_12

// Socket #5
// #1 I2SO(24)  (output only)
// #2 I2SO(25)  (output only)
// #3 I2SO26)  (output only)
// #4 I2SO(27)  (output only)
// #5 GPIO_NUM_14
// #6 GPIO_NUM_13
// #7 GPIO_NUM_15
// #8 GPIO_NUM_12
```
