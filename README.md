# matlab_week12


% 1번 문제 시작
clear; clc;

% (a) 원본 벡터 x 생성
x = [21, 22, NaN, 23, 24, 120, 25, NaN, 26, 27];

% (b) isnan을 사용하여 결측치 위치를 논리 벡터 idx_missing에 저장
idx_missing = isnan(x);

% (c) 결측치를 제외하고 계산한 평균 mu0, 표준편차 sig0 저장
% 'omitnan' 옵션을 사용하여 NaN 값을 제외하고 계산합니다.
mu0 = mean(x, 'omitnan');
sig0 = std(x, 'omitnan');

% (d) 평균에서 3*sigma를 초과하여 벗어난 이상치 위치를 idx_outlier에 저장
% 절댓값 함수 abs를 이용해 평균과의 차이가 3*sig0보다 큰 지점을 찾습니다.
idx_outlier = abs(x - mu0) > (3 * sig0);

% (e) 원본 벡터 복사 후 결측치와 이상치 위치를 모두 NaN으로 변경
x_temp = x;
x_temp(idx_missing | idx_outlier) = NaN;

% (f) x_temp의 NaN 값을 x_temp의 평균값(NaN 제외)으로 대체하여 x_clean 생성
mean_temp = mean(x_temp, 'omitnan');
x_clean = x_temp;
x_clean(isnan(x_clean)) = mean_temp;

% (g) 최종 x_clean의 평균과 표준편차 계산
mu_clean = mean(x_clean);
sig_clean = std(x_clean);

% (h) 원본 데이터 x와 정제 데이터 x_clean 시각화
figure;
plot(x, 'ro--', 'LineWidth', 1.5, 'DisplayName', 'Original (x)'); hold on;
plot(x_clean, 'bs-', 'LineWidth', 1.5, 'DisplayName', 'Cleaned (x\_clean)'); hold off;
title('Sensor Data Cleaning Result');
xlabel('Index'); ylabel('Value');
legend('Location', 'best');
grid on;

% 결과 출력
disp('[(c) 결측치 제외 초기 통계치]');
fprintf('mu0 = %.4f, sig0 = %.4f\n\n', mu0, sig0);
disp('[(g) 최종 정제 데이터 통계치]');
fprintf('mu_clean = %.4f, sig_clean = %.4f\n', mu_clean, sig_clean);




% 2번 문제 시작
clear; clc;

% (a) 숫자 행렬 A 생성
A = [10 200 0.5; 
     12 180 0.7; 
     15 220 0.6; 
     20 250 0.9; 
     25 300 1.1];

% (b) 각 열의 최솟값을 colMin, 최댓값을 colMax에 저장
colMin = min(A);
colMax = max(A);

% (c) 각 열을 독립적으로 Min-Max 정규화하여 A_norm 생성
% 원문 텍스트에는 띄어쓰기(A norm)로 되어있으나 변수명 규칙에 따라 A_norm으로 생성합니다.
A_norm = (A - colMin) ./ (colMax - colMin);

% (d) 정규화된 행렬 A_norm에서 각 행의 평균값 계산 (2번째 차원인 행 기준)
rowMean = mean(A_norm, 2);

% (e) rowMean이 가장 큰 행의 번호를 idx에 저장
[~, idx] = max(rowMean);

% (f) idx에 해당하는 원본 행과 정규화된 행 추출
bestOriginal = A(idx, :);
bestNormalized = A_norm(idx, :);



% 3번 문제 시작
clear; clc;

% (a) Channel, Signal, Noise 변수 각각 생성 후 table T 생성
Channel = {'CH1'; 'CH2'; 'CH3'; 'CH4'; 'CH5'; 'CH6'; 'CH7'; 'CH8'};
Signal = [18.2; 15.5; 21.0; 11.7; 25.3; 19.4; 28.6; 16.8];
Noise = [2.1; 3.4; 2.8; 4.2; 3.0; 5.1; 2.9; 3.7];
T = table(Channel, Signal, Noise);

% (b) SignalToNoise 계산 및 새 변수로 추가
T.SignalToNoise = T.Signal ./ T.Noise;

% (c) SignalToNoise의 평균값을 meanSNR에 저장
meanSNR = mean(T.SignalToNoise);

% (d) 조건에 맞는 행 추출하여 Thigh에 저장
Thigh = T(T.SignalToNoise > meanSNR, :);

% (e) Thigh에서 SignalToNoise 열만 숫자 벡터로 추출
snrVec = Thigh{:, 'SignalToNoise'};

% (f) snrVec의 분산 계산
varSNR = var(snrVec);




% 4번 문제 시작
clear; clc;

% (a), (b) 데이터 불러오기 및 변수명 직접 지정
% (wine.data 파일이 현재 폴더에 있다고 가정합니다.)
Wine = readtable('wine.data', 'FileType', 'text', 'ReadVariableNames', false);
Wine.Properties.VariableNames = {'Class', 'Alcohol', 'MalicAcid', 'Ash', 'Alcalinity', ...
    'Magnesium', 'Phenols', 'Flavanoids', 'Nonflavanoid', 'Proanthocyanins', ...
    'ColorIntensity', 'Hue', 'OD280', 'Proline'}; 
% 원문 'Color Intensity'는 공백이 있어 변수명으로 부적절하므로 공백을 제거하여 씁니다.

% (c) 세 변수만 선택하여 숫자 행렬 X 생성
X = Wine{:, {'Alcohol', 'MalicAcid', 'ColorIntensity'}};

% (d) Z-score 방식으로 표준화
X_std = zscore(X);

% (e) 각 행의 Euclidean norm 계산 (2-norm을 각 행 단위로 계산)
normVec = vecnorm(X_std, 2, 2);

% (f) 90번째 백분위수 계산
cutoff = prctile(normVec, 90);

% (g) 조건에 맞는 행 추출
T_top = Wine(normVec >= cutoff, :);

% (h) 특정 변수만 table 형태로 출력
result_T_top = T_top(:, {'Class', 'Alcohol', 'MalicAcid', 'ColorIntensity'});
disp(result_T_top);




% 5번 문제 시작
clear; clc;

% 난수 seed 고정
rng('default');

% (a) 평균 50, 표준편차 5를 갖는 길이 100의 열벡터 y 생성
y = 50 + 5 * randn(100, 1);

% (b) 특정 위치에 이상치 삽입
y([10, 25, 40, 70, 90]) = [90; 95; 5; 100; 0];

% (c) 1사분위수(25%), 3사분위수(75%) 계산
Q1 = quantile(y, 0.25);
Q3 = quantile(y, 0.75);

% (d) IQR 값 계산
IQR_val = Q3 - Q1;

% (e) 하한값, 상한값 계산
lower = Q1 - 1.5 * IQR_val;
upper = Q3 + 1.5 * IQR_val;

% (f) 이상치 위치를 논리 벡터에 저장
idx_outlier = (y < lower) | (y > upper);

% (g) 이상치 제외 데이터 저장 및 중앙값 계산
y_clean = y(~idx_outlier);
med_clean = median(y_clean);




% 6번 문제 시작
clear; clc;

% (a) DeviceData 테이블 생성
Device = {'D1';'D2';'D3';'D4';'D5';'D6';'D7';'D8';'D9';'D10';'D11';'D12'};
Power = [110; 130; 125; 160; 170; 150; 190; 200; 210; 180; 220; 240];
Throughput = [42; 50; 48; 61; 65; 57; 72; 75; 79; 69; 83; 91];
DeviceData = table(Device, Power, Throughput);

% (b) 점 표기법으로 데이터 추출
power_val = DeviceData.Power;
throughput_val = DeviceData.Throughput;

% (c) 상관계수 행렬 계산 및 값 추출
R = corrcoef(power_val, throughput_val);
rValue = R(1,2);

% (d) 상관계수에 따른 문자열 출력
if rValue >= 0.7
    disp('Strong correlation');
else
    disp('Weak correlation');
end

% (e), (f) 산점도 그리기 및 그래프 서식 지정
figure;
scatter(power_val, throughput_val, 'filled');
xlabel('Power'); 
ylabel('Throughput'); 
title('Power vs Throughput Relationship');
grid on;
% 축 글꼴 크기와 축 선 두께 조정
set(gca, 'FontSize', 12, 'LineWidth', 1.5);




% 7번 문제 시작
clear; clc;

% (a) table Battery 생성
Material = {'A';'A';'A';'A';'B';'B';'B';'B';'C';'C';'C';'C'};
EnergyDensity = [245; 252; 238; 260; 310; 295; 305; 318; 180; 190; 176; 185];
Battery = table(Material, EnergyDensity);

% (b) 논리 인덱스 생성
idxA = strcmp(Battery.Material, 'A');
idxB = strcmp(Battery.Material, 'B');
idxC = strcmp(Battery.Material, 'C');

% (c) 논리 인덱싱을 이용한 평균 계산
meanA = mean(Battery.EnergyDensity(idxA));
meanB = mean(Battery.EnergyDensity(idxB));
meanC = mean(Battery.EnergyDensity(idxC));

% (d) 표준편차 계산
stdA = std(Battery.EnergyDensity(idxA));
stdB = std(Battery.EnergyDensity(idxB));
stdC = std(Battery.EnergyDensity(idxC));

% (e) 요약 table Summary 생성
Summary = table({'A';'B';'C'}, [meanA; meanB; meanC], [stdA; stdB; stdC], ...
    'VariableNames', {'Material', 'Mean', 'Std'});
disp('[(e) 수동으로 생성한 Summary table]');
disp(Summary);

% (f) groupsummary 함수를 활용한 table G 생성
G = groupsummary(Battery, 'Material', {'mean', 'std'});
disp('[(f) groupsummary 함수로 생성한 G table]');
disp(G);




% 8번 문제 시작
clear; clc;

% (a) 데이터를 table Robot으로 생성
Speed = [1.2; 1.5; 1.7; 2.0; 2.2; 2.4; 2.6; 2.8; 3.0; 3.2; 3.4; 3.6; 3.8; 4.0; 4.2];
Torque = [15; 18; 21; 24; 26; 29; 31; 35; 38; 41; 43; 47; 50; 54; 58];
SlipRate = [0.08; 0.10; 0.12; 0.15; 0.18; 0.21; 0.22; 0.25; 0.27; 0.30; 0.33; 0.35; 0.39; 0.42; 0.45];
EnergyUse = [42; 48; 53; 61; 66; 72; 77; 85; 91; 98; 105; 113; 121; 130; 140];
Robot = table(Speed, Torque, SlipRate, EnergyUse);

% (b) 행렬 X로 변환
X = table2array(Robot);

% (c) 산점도 행렬 그리기
figure;
plotmatrix(X);
title('Scatter Plot Matrix of Robot Data');

% (d) 분산 계산 (행벡터 생성)
varVec = var(X);

% (e) 가장 큰 값을 갖는 인덱스 찾기
[~, idxMax] = max(varVec);

% (f) 가장 분산이 큰 변수 이름 추출
maxVarName = Robot.Properties.VariableNames{idxMax};
disp(['가장 분산이 큰 변수명: ', maxVarName]);




% 9번 문제 시작
clear; clc;

% (a) 데이터 불러오기 (train.csv 파일이 있어야 실행됨)
T = readtable('train.csv');

% (b) Age 결측치 개수 파악
numMissingAge = sum(isnan(T.Age));

% (c) 결측치 제외 Age 평균 계산 후 NaN을 해당 평균으로 대체
meanAge = mean(T.Age, 'omitnan');
T.Age(isnan(T.Age)) = meanAge;

% (d) Fare의 평균과 표준편차 계산
muFare = mean(T.Fare, 'omitnan');
sigFare = std(T.Fare, 'omitnan');

% (e) 30(3*Sigma 오타) 기준으로 Fare 이상치가 아닌 행만 추출 
% |Fare - Mean| <= 3*Std 조건을 만족하는 행들만 필터링합니다.
T_clean = T(abs(T.Fare - muFare) <= 3 * sigFare, :);

% (f) Survived=0 인 승객의 평균 나이 계산
meanAge0 = mean(T_clean.Age(T_clean.Survived == 0), 'omitnan');

% (g) Survived=1 인 승객의 평균 나이 계산
meanAge1 = mean(T_clean.Age(T_clean.Survived == 1), 'omitnan');

% (h) 결과를 포함하는 table 생성
Result = table([0; 1], [meanAge0; meanAge1], 'VariableNames', {'Survived', 'MeanAge'});
disp(Result);




% 10번 문제 시작
clear; clc;

% (a) TrainLog 테이블 생성
Epoch = (1:8)';
LossA = [2.40; 1.95; 1.62; 1.31; 1.05; 0.86; 0.70; 0.58];
LossB = [2.55; 2.10; 1.80; 1.50; 1.25; 1.03; 0.86; 0.93];
LossC = [2.70; 2.20; 1.90; 1.63; 1.42; 1.21; 1.05; 0.72];
AccA = [0.42; 0.50; 0.58; 0.64; 0.70; 0.75; 0.79; 0.82];
AccB = [0.40; 0.47; 0.53; 0.60; 0.66; 0.70; 0.74; 0.78];
AccC = [0.38; 0.45; 0.51; 0.57; 0.62; 0.67; 0.70; 0.73];

TrainLog = table(Epoch, LossA, LossB, LossC, AccA, AccB, AccC);

% (b) 2행 1열 타일 레이아웃 생성
figure;
tiledlayout(2, 1);

% (c), (e) 첫 번째 타일: Loss 그래프
nexttile;
plot(TrainLog.Epoch, TrainLog.LossA, '-o', ...
     TrainLog.Epoch, TrainLog.LossB, '-s', ...
     TrainLog.Epoch, TrainLog.LossC, '-^', 'LineWidth', 1.5);
title('Loss over Epochs');
xlabel('Epoch'); ylabel('Loss');
legend('LossA', 'LossB', 'LossC');
grid on;

% (d), (e) 두 번째 타일: Accuracy 그래프
nexttile;
plot(TrainLog.Epoch, TrainLog.AccA, '-o', ...
     TrainLog.Epoch, TrainLog.AccB, '-s', ...
     TrainLog.Epoch, TrainLog.AccC, '-^', 'LineWidth', 1.5);
title('Accuracy over Epochs');
xlabel('Epoch'); ylabel('Accuracy');
legend('AccA', 'AccB', 'AccC');
grid on;

% (f) 전체 레이아웃 제목 설정
sgtitle('Training Dashboard');





% 11번 문제 시작
clear; clc;

% (a) 행렬 A 생성
A = [ 3 -1  5 -2  4;
     -4  6 -3  2  1;
      7 -6  8 -1  0;
     -2  4 -6  9  3;
      5 -3  2 -4  6];

% (b) A 복사하여 A_clean 생성
A_clean = A;

% 크기 확인
[rows, cols] = size(A_clean);

% (c), (d) 중첩 for문으로 모든 원소 검사 및 음수를 0으로 변경
for i = 1:rows
    for j = 1:cols
        if A_clean(i,j) < 0
            A_clean(i,j) = 0;
        end
    end
end

% (e) 정제 전후 출력
disp('[(e) 정제 전 원본 행렬 A]');
disp(A);
disp('[(e) 정제 후 결과 행렬 A_clean]');
disp(A_clean);




% 12번 문제 시작
clear; clc;

% (a) 난수 seed 고정
rng('default');

% (b) 열벡터 t 생성
t = (1:120)';

% (c) signal 벡터 생성
signal = 30 + 4 * sin(t/8) + randn(120,1);

% (d) 특정 값을 NaN으로 교체
signal([15, 45, 90]) = NaN;

% (e) 극단적 이상치 삽입
signal(30) = 80; signal(75) = -20; signal(110) = 95;

% (f) 결측치 위치와 개수 찾기
idxMissing = isnan(signal);
numMissing = sum(idxMissing);

% (g) 결측치 평균 대체하여 signalFilled 생성
signalFilled = signal;
signalFilled(idxMissing) = mean(signal, 'omitnan');

% (h) 30(3*sigma의 오타) 기준 이상치 논리벡터 추출
mu_sig = mean(signalFilled);
std_sig = std(signalFilled);
idxOutlier = abs(signalFilled - mu_sig) > (3 * std_sig);

% (i) signalClean 생성 및 이상치를 NaN으로 교체
signalClean = signalFilled;
signalClean(idxOutlier) = NaN;

% (j) NaN이 아닌 값만 추출
validSignal = signalClean(~isnan(signalClean));

% (k) Min-Max 정규화 수행
normSignal = (validSignal - min(validSignal)) ./ (max(validSignal) - min(validSignal));

% (l) 정규화된 데이터의 평균 및 분산 저장
finalMean = mean(normSignal);
finalVar = var(normSignal);

% (m) 그래프 시각화 (2타일)
figure;
tiledlayout(2, 1);
nexttile; plot(validSignal, 'b-'); title('Valid Signal'); grid on;
nexttile; plot(normSignal, 'r-'); title('Normalized Signal'); grid on;




% 13번 문제 시작
clear; clc;

% (a) 격자 행렬 X, Y 생성
[X, Y] = meshgrid(-5:0.05:5, -5:0.05:5);

% (b) 원소별 연산으로 곡면 높이 행렬 Z 계산 (.* 과 .^ 사용)
Z = exp(-0.08 * (X.^2 + Y.^2)) .* sin(3*X) .* cos(2*Y) + 0.15 * sin(X.*Y);

% (c) 3차원 곡면 그래프 그리기
figure;
surf(X, Y, Z);

% (d) 색 변화 부드럽게 처리 및 colorbar 추가
shading interp;
colorbar;

% (e) 축 라벨 지정
xlabel('x-axis'); 
ylabel('y-axis'); 
zlabel('z=f(x,y)');

% (f) 그래프 제목 지정
title('Detailed Surface Plot of a Multivariable Function');

% (g) grid 적용 및 축 글자 크기 조정
grid on;
set(gca, 'FontSize', 12);

% (h) 관찰 각도 지정
view(45, 30);

% (i) z=0 평면 반투명 표시 추가
hold on;
surf(X, Y, zeros(size(Z)), 'FaceAlpha', 0.5, 'EdgeColor', 'none');

% (j) Z의 최대, 최소값 계산 ('all'을 사용해 전체 원소 중 최대/최소 도출)
maxZ = max(Z, [], 'all');
minZ = min(Z, [], 'all');

% (k) 해당 좌표값 찾아 행벡터로 저장
[r_max, c_max] = find(Z == maxZ);
[r_min, c_min] = find(Z == minZ);
maxPoint = [X(r_max, c_max), Y(r_max, c_max), maxZ];
minPoint = [X(r_min, c_min), Y(r_min, c_min), minZ];

% (l) 극점에 마커 표시 후 범례(legend) 지정
plot3(maxPoint(1), maxPoint(2), maxPoint(3), 'r^', 'MarkerSize', 12, 'MarkerFaceColor', 'r');
plot3(minPoint(1), minPoint(2), minPoint(3), 'bv', 'MarkerSize', 12, 'MarkerFaceColor', 'b');
legend('Surface', 'z=0 plane', 'Maximum point', 'Minimum point', 'Location', 'best');
hold off;

% (m) 결과를 PNG 파일로 저장
saveas(gcf, 'complex_surface.png');
