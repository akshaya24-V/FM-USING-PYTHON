# FM-USING-PYTHON

# Aim


To implement and analyze frequency modulation (FM) using Python's NumPy and Matplotlib libraries. 

# Apparatus Required

1.	Software: Python with NumPy and Matplotlib libraries
2.	Hardware: Personal Computer
  
# Theory

Frequency Modulation (FM) is a method of transmitting information over a carrier wave by varying its frequency in accordance with the amplitude of the input signal (message signal). The frequency of the carrier wave is varied according to the instantaneous amplitude of the message signal. The general form of an FM signal is:



# Algorithm


1.	Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
2.	Generate Time Axis: Create a time vector for the signal duration.
3.	Generate Message Signal: Define the message signal as a cosine wave.
4.	Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
5.	Generate FM Signal: Apply the FM modulation formula to obtain the modulated signal.
6.	Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.

# Program

import numpy as np

import matplotlib.pyplot as plt

Am=3.2

Ac=6.4

fc=2800

fm=280

fs=28000

beta=3.3

t=np.arange(0, 2/fm, 1/fs)

m=Am* np.cos(2*np.pi*fm*t)


c=Ac* np.cos(2*3.14*fc*t)

efm=Ac*np.cos((2*np.pi*fc*t)+beta*np.sin(2*np.pi*fm*t))

plt.subplot(3, 1, 1)

plt.plot(t, m)

plt.show()

plt.subplot(3, 1, 2)

plt.plot(t, c)

plt.show()

plt.subplot(3, 1, 3)

plt.plot(t, efm)

plt.show()

# Output Waveform

<img width="725" height="583" alt="image" src="https://github.com/user-attachments/assets/e2036d8a-3e93-444c-b04a-cf22721095c1" />



# Tabular Column

<img width="1600" height="885" alt="image" src="https://github.com/user-attachments/assets/6f31139d-81ea-431c-81ee-4ac41b539c4b" />


# Calculation

<img width="977" height="1223" alt="image" src="https://github.com/user-attachments/assets/d7bbe92c-949e-46c5-9365-608d5cbf4980" />



# Result


The message signal, carrier signal, and frequency modulated (FM) signal will be displayed in separate plots. The modulated signal will show frequency variations corresponding to the amplitude of the message signal.
