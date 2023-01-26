1. What is reservoir computing?

Reservoir computing is an approach to make machine learning algorithms run faster. The word reservoir refers to a dynamical system. The reservoir consists of a bunch of recurrently connected units that are connected randomly. Reservoir computing is a novel approach to recurrent neural network training with the advantage of a very simple and linear learning algorithm. It can in theory approximate arbitrary nonlinear dynamical systems with arbitrary precision, has an inherent temporal processing capability and is therefore well suited for many nonlinear audio processing problems. Always when nonlinear relationships are present in the data and time information is crucial, reservoir computing can be applied.
***

2. why is it a powerful tool? 

The function of the reservoir can be compared to that of the kernel in support vector machines be compared to that of the kernel in support vector machines [7], with the crucial difference that reservoirs are inherently temporal and therefore well suited for audio signals: inputs drive the non linear reservoir and produce a high-dimensional dynamical ”echo response”, which is used as a non-orthogonal basis to reconstruct the desired output signals by a linear combination. This strategy has the advantage that the recurrent network is fixed and simple offline or online algorithms for linear regression can compute the output weights, therefore training cannot get stuck in a local minima. It has been demonstrated on a number of benchmark tasks, that reservoir computing methods are often able to vastly outperform other state-of-the-art algorithms for nonlinear dynamical system modeling.
***


3. Difference between Traditional ANN Approach and Reservoir Approach

![image](https://user-images.githubusercontent.com/123546909/214536255-7379b7b6-4ffe-484e-b68b-1488a6e76c18.png)
![image](https://user-images.githubusercontent.com/123546909/214536278-380519b9-8710-4bd4-a959-0c3fcab1dc81.png)
***



4. Application areas
* Many things normal neural networks can do
* Classification (image, speech, etc.)
* Excellent for processing time-domain data
* Nonlinear forecasting
* Nonlinear control
***


5. Simulations in audio prediction

Figures below show the performance comparison of reservoir computing and commonly-used alternative methods in audio prediction. To compare the methods, two different audio examples were taken from [1](the links for the audio is provided below) both with a duration of five seconds and a sampling rate of 44100 Hz. The first one is a short recording of a Jazz quartet and the second an orchestra composition by Beethoven. 27 dropout were generated at random locations within each audiofile, resulting in two percent of corrupted audio. A short extract with dropouts from the first audio example is shown in Figure 3. The prediction performance of reservoir computing for both examples is compared to two commonly used alternative models: a pattern matching algorithm (PatMat) and a linear autoregressive (AR) model.


Figure 1: Extract from the Jazz audio example of the nonlinear audio prediction task. Dropouts are marked with dotted lines.
![image](https://user-images.githubusercontent.com/123546909/214537096-7df0b7fd-60ce-4347-a22e-25558f609051.png)

Table 1: Test error NRMSEtest calculated from the dropout regions of both audio examples of the nonlinear audio prediction task.

![image](https://user-images.githubusercontent.com/123546909/214536509-6fcfc0fd-70d2-4a04-be69-7cc3011acd30.png)

Figure 2: Example dropout of the audio prediction task. The original signal is plotted in light gray, the predicted signal in dark gray.
Beginning and ending of the dropout is marked with dotted lines.

![image](https://user-images.githubusercontent.com/123546909/214536547-adb81651-cdc7-4f88-98b2-e7c1590c517f.png)

To conclude that reservoir computing is the optimal method for audio prediction with the least errors.

The links for the audios:

[Original Beethoven](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/Original%20Jazz.wav)

[Dropouts Beethoven](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/Dropouts%20Beethoven.wav)

[Reservoir Computing Beethoven](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/ReservoirComputing%20Beethoven.wav)

[AR Beethoven](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/AR%20Beethoven.wav)

[PatMat Beethoven](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/PatMat%20Beethoven.wav)

[Dropouts Jazz](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/Dropouts%20Jazz.wav)

[Reservoir Computing Jazz](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/ReservoirComputing%20Jazz.wav)

[AR Jazz](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/AR%20Jazz.wav)

[PatMat Jazz](https://github.com/SYMnuonuo/-Reservoir-Computing-Group-8/blob/main/PatMat%20Jazz.wav)

**References: [1]**



