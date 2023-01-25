1. What is reservoir computing?

Reservoir computing is an approach to make machine learning algorithms run faster. The word reservoir refers to a dynamical system. The reservoir consists of a bunch of recurrently connected units that are connected randomly. Reservoir computing is a novel approach to recurrent neural network training with the advantage of a very simple and linear learning algorithm. It can in theory approximate arbitrary nonlinear dynamical systems with arbitrary precision, has an inherent temporal processing capability and is therefore well suited for many nonlinear audio processing problems. Always when nonlinear relationships are present in the data and time information is crucial, reservoir computing can be applied.

2. Difference between Traditional ANN Approach and Reservoir Approach

![image](https://user-images.githubusercontent.com/123546909/214532308-55429882-3612-4fd3-a20a-187ecfe189d1.png)
![image](https://user-images.githubusercontent.com/123546909/214532353-8dc3c789-9995-4743-b5b2-075d1ccd85f2.png)

 
 

3. Application areas
* 	Many things normal neural networks can do
* 	Classification (image, speech, etc.)
* 	Excellent for processing time-domain data
*       Nonlinear forecasting
* 	Nonlinear control

4. Simulations

Figures below show the performance comparison of reservoir computing and commonly-used alternative methods in audio prediction. To compare the methods,two different audio examples were taken from [1](the links for the audio is provided below) both with a duration of five seconds and a sampling rate of 44100 Hz. The first one is a short recording of a Jazz quartet and the second an orchestra composition by Beethoven. 27 dropout were generated at random locations within each audiofile, resulting in two percent of corrupted audio. A short extract with dropouts from the first audio example is shown in Figure 3. The prediction performance of reservoir computing for both examples is compared to two commonly used alternative models: a pattern matching algorithm (PatMat) and a linear autoregressive (AR) model.

Figure 1: Extract from the Jazz audio example of the nonlinear        

![image](https://user-images.githubusercontent.com/123546909/214534078-91f916cc-c9e9-4ffc-a95d-fbb8518f667c.png)

Table 1: Test error NRMSEtest calculated from the dropout regions of both audio examples of the nonlinear audio prediction
task.

![image](https://user-images.githubusercontent.com/123546909/214534309-1cb66b77-6d09-4cfc-88bf-b51a76fc9d7e.png)


Figure 4: Example dropout of the audio prediction task. The original
signal is plotted in light gray, the predicted signal in dark gray.
Beginning and ending of the dropout is marked with dotted lines.

![image](https://user-images.githubusercontent.com/123546909/214534397-14645e60-9b44-4509-8b94-067fb9dd4675.png)

To conclude that reservoir computing is the optimal method for audio prediction with the least errors.

The links for the audios:




