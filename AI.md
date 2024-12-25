# 자세영상 CSV와 관절을 추출한다.


```python
import cv2
import mediapipe as mp
import numpy as np
import pandas as pd

mp_drawing = mp.solutions.drawing_utils
mp_pose = mp.solutions.pose
pose = mp_pose.Pose(min_detection_confidence=0.5, min_tracking_confidence=0.5)
#print(pose)   # mediapipe.python.solutions.pose.Pose

video_path = 'sample\\<영상파일이름>.mp4'
cap = cv2.VideoCapture(video_path)


#check if the video capture is open
if(cap.isOpened() == False):
    print("Error Opening Video Stream Or File")

w = round(cap.get(cv2.CAP_PROP_FRAME_WIDTH)) #폭
h = round(cap.get(cv2.CAP_PROP_FRAME_HEIGHT)) #높이
fps = cap.get(cv2.CAP_PROP_FPS) #프레임

#Colab은 C랑 C++사용
fourcc = cv2.VideoWriter_fourcc(*'DIVX') # 'D'. 'I'. 'V'. 'X' <- 이렇게 사용인데 *은 언팩 펼쳐짐  프레임을 파일에 넣을 수 있음

# 1프레임과 다음 프레임 사이의 간격 설정
delay = round(1000/fps)

# 영상 저장
# cv2.VideoWriter 객체 생성, 속성값 입력
out = cv2.VideoWriter('datamovie\\<영상파일이름>.mp4', fourcc, 20.0, (w, h))    #프레임수, 비디오 크기, 비디오파일 저장을 위한 스트림 생성

# landmark를 csv 파일에 저장하기 위한 자료구조
landmark_list = []  # 한개의 프레임에 포함된 관절좌표,visibility를 한행으로 표현(2차원 배열)

frame_cnt = 0

bone_idx = [11,12,13,14,15,16,23,24,25,25,27,28]

tmp_col = '''LS_x, LS_y, LS_z, RS_x, RS_y, RS_z, LFA_x, LFA_y, LFA_z, RFA_x, RFA_y, RFA_z, LH_x, LH_y, LH_z, RH_x, RH_y, RH_z,
             LUL_x,  LUL_y, LUL_z, RUL_x, RUL_y, RUL_z, LL_x, LL_y, LL_z, RL_x, RL_y, RL_z, LF_x, LF_y, LF_z, RF_x, RF_y, RF_z'''
columns = [ tok.strip() for tok in tmp_col.split(',')]

df = pd.DataFrame( columns=columns)

while(cap.isOpened()):
    ret, frame = cap.read()
    #print('프레임 시작')
    if ret == True:

        #frame = cv2.flip(frame, 1)    # 영상을 좌우 반전할 때(반전 영상을 생성할 때 유용함)

        # cv2.imshow('Frame', frame) #처음만 이거하면 너무 느려서 주석처리 해야함
        frame_cnt += 1

        if cv2.waitKey(25)  == ord('q'):
            break

        #image = cv2.cvtColor(cv2.flip(frame, 1), cv2.COLOR_BGR2RGB)  # OpenCV는 BGR 형식이지만 MediaPipe는 RGB형식
        image = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        image.flags.writeable = False

        results = pose.process(image)      # results.pose_landmarks 에 랜드마크 정보가 저장됨 관절 정보
        image.flags.writeable = True
        image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
        mp_drawing.draw_landmarks(image, results.pose_landmarks, mp_pose.POSE_CONNECTIONS)  # 랜드마크 정보를 사용하여 연결선을 그림

        out.write(image)   # 관절 위치가 적색으로 표시된 이미지를 비디오 파일에 저장 처음만 이것도 주석처리

        if results.pose_landmarks==None: # 없는경우 오류나서 사용
            print('frame',frame_cnt, None)
        else:
            df_row = []

            for idx in bone_idx: # 미디어 파이프가 가지고있는 관절의 번호
                '''
                frame_landmark.append((round(results.pose_landmarks.landmark[idx].x,5),
                                       round(results.pose_landmarks.landmark[idx].y,5),
                                       round(results.pose_landmarks.landmark[idx].z,5),
                                       round(results.pose_landmarks.landmark[idx].visibility,5)))'''
                # 한행에 컬럼을 추가
                df_row.extend([round(results.pose_landmarks.landmark[idx].x,5),  # 소수점 나오는데 5자리까지만해서 반올림
                               round(results.pose_landmarks.landmark[idx].y,5),  # append 원소 하나 추가임 [ [1], [2]] extend 원소 하나 확장임 [ 1, 2 ]
                               round(results.pose_landmarks.landmark[idx].z,5)]) # 한행을 써야하는데 2차원이면 힘듬

            df.loc[len(df.index)] = df_row   # 한 행 추가

        #break  # 첫 프레임만 확인하려면 break 활성화
    else:
        break

display(df)

# csv 파일에 저장
df.to_csv('datacsv\\<영상파일이름>.csv', header=True, index=False)

print('총 프레임 수={}'.format(len(df)))

cap.release()
out.release()
cv2.destroyAllWindows()
```

# LSTM 학습용 데이터 전처리 및 Training
* 72개의 데이터 csv를 로드한다


```python
import pandas as pd
import numpy as np
```


```python
sqaut_hand0_0 = pd.read_csv('datacsv\\sqaut_hand0_0.csv')
sqaut_hand0_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53247</td>
      <td>0.37793</td>
      <td>-0.25261</td>
      <td>0.53017</td>
      <td>0.38226</td>
      <td>0.08762</td>
      <td>0.46889</td>
      <td>0.38497</td>
      <td>-0.36566</td>
      <td>0.47351</td>
      <td>...</td>
      <td>-0.00648</td>
      <td>0.54720</td>
      <td>0.67025</td>
      <td>-0.00648</td>
      <td>0.54281</td>
      <td>0.78612</td>
      <td>0.12587</td>
      <td>0.54447</td>
      <td>0.77309</td>
      <td>0.34984</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53244</td>
      <td>0.38154</td>
      <td>-0.23441</td>
      <td>0.53245</td>
      <td>0.38736</td>
      <td>0.10851</td>
      <td>0.46765</td>
      <td>0.38655</td>
      <td>-0.32589</td>
      <td>0.47512</td>
      <td>...</td>
      <td>-0.02403</td>
      <td>0.54498</td>
      <td>0.67089</td>
      <td>-0.02403</td>
      <td>0.54327</td>
      <td>0.78619</td>
      <td>0.09496</td>
      <td>0.54604</td>
      <td>0.77306</td>
      <td>0.31309</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53235</td>
      <td>0.38889</td>
      <td>-0.23689</td>
      <td>0.53238</td>
      <td>0.39805</td>
      <td>0.10462</td>
      <td>0.46689</td>
      <td>0.38878</td>
      <td>-0.33318</td>
      <td>0.47348</td>
      <td>...</td>
      <td>-0.03134</td>
      <td>0.54544</td>
      <td>0.67206</td>
      <td>-0.03134</td>
      <td>0.54375</td>
      <td>0.78511</td>
      <td>0.08632</td>
      <td>0.54620</td>
      <td>0.77302</td>
      <td>0.29948</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53233</td>
      <td>0.39059</td>
      <td>-0.23409</td>
      <td>0.53234</td>
      <td>0.39967</td>
      <td>0.10093</td>
      <td>0.46576</td>
      <td>0.38914</td>
      <td>-0.32939</td>
      <td>0.47264</td>
      <td>...</td>
      <td>-0.03496</td>
      <td>0.54560</td>
      <td>0.67233</td>
      <td>-0.03496</td>
      <td>0.54371</td>
      <td>0.78486</td>
      <td>0.07783</td>
      <td>0.54617</td>
      <td>0.77288</td>
      <td>0.28747</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52965</td>
      <td>0.39657</td>
      <td>-0.21984</td>
      <td>0.53228</td>
      <td>0.40399</td>
      <td>0.10364</td>
      <td>0.46043</td>
      <td>0.39148</td>
      <td>-0.30703</td>
      <td>0.47048</td>
      <td>...</td>
      <td>-0.04629</td>
      <td>0.54570</td>
      <td>0.67433</td>
      <td>-0.04629</td>
      <td>0.54374</td>
      <td>0.78442</td>
      <td>0.05586</td>
      <td>0.54614</td>
      <td>0.77274</td>
      <td>0.26394</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>230</th>
      <td>0.54861</td>
      <td>0.35993</td>
      <td>-0.23025</td>
      <td>0.54413</td>
      <td>0.36470</td>
      <td>0.05102</td>
      <td>0.54851</td>
      <td>0.45503</td>
      <td>-0.24432</td>
      <td>0.54323</td>
      <td>...</td>
      <td>-0.00406</td>
      <td>0.53877</td>
      <td>0.66494</td>
      <td>-0.00406</td>
      <td>0.54437</td>
      <td>0.78242</td>
      <td>0.08686</td>
      <td>0.54874</td>
      <td>0.75796</td>
      <td>0.24686</td>
    </tr>
    <tr>
      <th>231</th>
      <td>0.54887</td>
      <td>0.35991</td>
      <td>-0.23493</td>
      <td>0.54416</td>
      <td>0.36462</td>
      <td>0.05024</td>
      <td>0.54758</td>
      <td>0.45510</td>
      <td>-0.24983</td>
      <td>0.54244</td>
      <td>...</td>
      <td>-0.00455</td>
      <td>0.53877</td>
      <td>0.66495</td>
      <td>-0.00455</td>
      <td>0.54411</td>
      <td>0.78250</td>
      <td>0.08493</td>
      <td>0.54859</td>
      <td>0.75800</td>
      <td>0.24717</td>
    </tr>
    <tr>
      <th>232</th>
      <td>0.54889</td>
      <td>0.35980</td>
      <td>-0.24024</td>
      <td>0.54443</td>
      <td>0.36451</td>
      <td>0.05129</td>
      <td>0.54573</td>
      <td>0.45542</td>
      <td>-0.25666</td>
      <td>0.54201</td>
      <td>...</td>
      <td>-0.00549</td>
      <td>0.53808</td>
      <td>0.66530</td>
      <td>-0.00549</td>
      <td>0.54372</td>
      <td>0.78266</td>
      <td>0.08537</td>
      <td>0.54862</td>
      <td>0.75797</td>
      <td>0.25186</td>
    </tr>
    <tr>
      <th>233</th>
      <td>0.54894</td>
      <td>0.35979</td>
      <td>-0.24267</td>
      <td>0.54459</td>
      <td>0.36448</td>
      <td>0.05087</td>
      <td>0.54487</td>
      <td>0.45569</td>
      <td>-0.25935</td>
      <td>0.54173</td>
      <td>...</td>
      <td>-0.00635</td>
      <td>0.53747</td>
      <td>0.66579</td>
      <td>-0.00635</td>
      <td>0.54346</td>
      <td>0.78278</td>
      <td>0.08721</td>
      <td>0.54864</td>
      <td>0.75788</td>
      <td>0.25581</td>
    </tr>
    <tr>
      <th>234</th>
      <td>0.54689</td>
      <td>0.35981</td>
      <td>-0.23013</td>
      <td>0.54718</td>
      <td>0.36441</td>
      <td>0.07629</td>
      <td>0.53668</td>
      <td>0.45576</td>
      <td>-0.24704</td>
      <td>0.54258</td>
      <td>...</td>
      <td>-0.01728</td>
      <td>0.53697</td>
      <td>0.66384</td>
      <td>-0.01728</td>
      <td>0.54255</td>
      <td>0.78342</td>
      <td>0.06661</td>
      <td>0.55019</td>
      <td>0.76152</td>
      <td>0.25009</td>
    </tr>
  </tbody>
</table>
<p>235 rows × 36 columns</p>
</div>




```python
sqaut_hand25_0 = pd.read_csv('datacsv\\sqaut_hand25_0.csv')
sqaut_hand25_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.47168</td>
      <td>0.37483</td>
      <td>-0.27298</td>
      <td>0.45301</td>
      <td>0.36981</td>
      <td>0.01680</td>
      <td>0.41037</td>
      <td>0.37332</td>
      <td>-0.36395</td>
      <td>0.40775</td>
      <td>...</td>
      <td>-0.07516</td>
      <td>0.50467</td>
      <td>0.61104</td>
      <td>-0.07516</td>
      <td>0.50345</td>
      <td>0.69436</td>
      <td>0.05445</td>
      <td>0.47064</td>
      <td>0.65114</td>
      <td>0.34841</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.46950</td>
      <td>0.37675</td>
      <td>-0.26197</td>
      <td>0.45322</td>
      <td>0.37567</td>
      <td>0.04420</td>
      <td>0.40999</td>
      <td>0.37762</td>
      <td>-0.35979</td>
      <td>0.40809</td>
      <td>...</td>
      <td>-0.07929</td>
      <td>0.50648</td>
      <td>0.61242</td>
      <td>-0.07929</td>
      <td>0.50333</td>
      <td>0.69449</td>
      <td>0.03132</td>
      <td>0.46889</td>
      <td>0.65112</td>
      <td>0.30801</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.46801</td>
      <td>0.38453</td>
      <td>-0.28164</td>
      <td>0.45323</td>
      <td>0.38297</td>
      <td>0.01949</td>
      <td>0.40837</td>
      <td>0.38588</td>
      <td>-0.36877</td>
      <td>0.40620</td>
      <td>...</td>
      <td>-0.09434</td>
      <td>0.50647</td>
      <td>0.61155</td>
      <td>-0.09434</td>
      <td>0.50453</td>
      <td>0.69474</td>
      <td>-0.00178</td>
      <td>0.46802</td>
      <td>0.65198</td>
      <td>0.35002</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.46738</td>
      <td>0.38646</td>
      <td>-0.28020</td>
      <td>0.45320</td>
      <td>0.38578</td>
      <td>0.01988</td>
      <td>0.40799</td>
      <td>0.38861</td>
      <td>-0.36682</td>
      <td>0.40509</td>
      <td>...</td>
      <td>-0.15372</td>
      <td>0.50646</td>
      <td>0.60894</td>
      <td>-0.15372</td>
      <td>0.50504</td>
      <td>0.69475</td>
      <td>-0.08711</td>
      <td>0.46805</td>
      <td>0.65318</td>
      <td>0.26948</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.46745</td>
      <td>0.39346</td>
      <td>-0.27639</td>
      <td>0.45208</td>
      <td>0.39364</td>
      <td>0.01661</td>
      <td>0.40618</td>
      <td>0.39480</td>
      <td>-0.35762</td>
      <td>0.40016</td>
      <td>...</td>
      <td>-0.25576</td>
      <td>0.50529</td>
      <td>0.60492</td>
      <td>-0.25576</td>
      <td>0.50632</td>
      <td>0.69476</td>
      <td>-0.19351</td>
      <td>0.46809</td>
      <td>0.65473</td>
      <td>0.26954</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>450</th>
      <td>0.48462</td>
      <td>0.33251</td>
      <td>-0.17530</td>
      <td>0.47145</td>
      <td>0.32790</td>
      <td>0.08385</td>
      <td>0.44635</td>
      <td>0.41268</td>
      <td>-0.11214</td>
      <td>0.45229</td>
      <td>...</td>
      <td>-0.04069</td>
      <td>0.49001</td>
      <td>0.58808</td>
      <td>-0.04069</td>
      <td>0.50350</td>
      <td>0.69015</td>
      <td>0.01052</td>
      <td>0.48172</td>
      <td>0.66026</td>
      <td>0.27443</td>
    </tr>
    <tr>
      <th>451</th>
      <td>0.48316</td>
      <td>0.33246</td>
      <td>-0.17789</td>
      <td>0.47144</td>
      <td>0.32776</td>
      <td>0.08333</td>
      <td>0.45110</td>
      <td>0.40886</td>
      <td>-0.11475</td>
      <td>0.44985</td>
      <td>...</td>
      <td>-0.04536</td>
      <td>0.49003</td>
      <td>0.58807</td>
      <td>-0.04536</td>
      <td>0.50370</td>
      <td>0.68993</td>
      <td>0.00661</td>
      <td>0.47998</td>
      <td>0.65884</td>
      <td>0.29354</td>
    </tr>
    <tr>
      <th>452</th>
      <td>0.48233</td>
      <td>0.32975</td>
      <td>-0.17865</td>
      <td>0.47184</td>
      <td>0.32518</td>
      <td>0.08662</td>
      <td>0.45085</td>
      <td>0.40070</td>
      <td>-0.11667</td>
      <td>0.45006</td>
      <td>...</td>
      <td>-0.05570</td>
      <td>0.49236</td>
      <td>0.58649</td>
      <td>-0.05570</td>
      <td>0.50398</td>
      <td>0.68863</td>
      <td>-0.00954</td>
      <td>0.47857</td>
      <td>0.65865</td>
      <td>0.29379</td>
    </tr>
    <tr>
      <th>453</th>
      <td>0.48166</td>
      <td>0.32872</td>
      <td>-0.17963</td>
      <td>0.47212</td>
      <td>0.32430</td>
      <td>0.08711</td>
      <td>0.43996</td>
      <td>0.40149</td>
      <td>-0.11775</td>
      <td>0.45029</td>
      <td>...</td>
      <td>-0.05685</td>
      <td>0.49357</td>
      <td>0.58616</td>
      <td>-0.05685</td>
      <td>0.50411</td>
      <td>0.68804</td>
      <td>-0.01018</td>
      <td>0.47781</td>
      <td>0.65808</td>
      <td>0.29905</td>
    </tr>
    <tr>
      <th>454</th>
      <td>0.48055</td>
      <td>0.33074</td>
      <td>-0.18076</td>
      <td>0.47197</td>
      <td>0.32549</td>
      <td>0.08636</td>
      <td>0.43834</td>
      <td>0.39527</td>
      <td>-0.12221</td>
      <td>0.44802</td>
      <td>...</td>
      <td>-0.05540</td>
      <td>0.49441</td>
      <td>0.59287</td>
      <td>-0.05540</td>
      <td>0.50427</td>
      <td>0.69029</td>
      <td>-0.00905</td>
      <td>0.47740</td>
      <td>0.65914</td>
      <td>0.30080</td>
    </tr>
  </tbody>
</table>
<p>455 rows × 36 columns</p>
</div>




```python
sqaut_hand45_0 = pd.read_csv('datacsv\\sqaut_hand45_0.csv')
sqaut_hand45_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.47410</td>
      <td>0.34103</td>
      <td>-0.27140</td>
      <td>0.43603</td>
      <td>0.35351</td>
      <td>0.08401</td>
      <td>0.40412</td>
      <td>0.36099</td>
      <td>-0.40240</td>
      <td>0.37594</td>
      <td>...</td>
      <td>-0.12705</td>
      <td>0.49481</td>
      <td>0.67699</td>
      <td>-0.12705</td>
      <td>0.50108</td>
      <td>0.80806</td>
      <td>-0.02376</td>
      <td>0.45280</td>
      <td>0.76133</td>
      <td>0.38584</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.47413</td>
      <td>0.34450</td>
      <td>-0.27984</td>
      <td>0.43586</td>
      <td>0.35523</td>
      <td>0.06137</td>
      <td>0.40412</td>
      <td>0.36076</td>
      <td>-0.40573</td>
      <td>0.37200</td>
      <td>...</td>
      <td>-0.16388</td>
      <td>0.49502</td>
      <td>0.67650</td>
      <td>-0.16388</td>
      <td>0.50109</td>
      <td>0.80793</td>
      <td>-0.08285</td>
      <td>0.45534</td>
      <td>0.76140</td>
      <td>0.43888</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.47292</td>
      <td>0.35104</td>
      <td>-0.27117</td>
      <td>0.43610</td>
      <td>0.35882</td>
      <td>0.06639</td>
      <td>0.40186</td>
      <td>0.36277</td>
      <td>-0.38887</td>
      <td>0.37041</td>
      <td>...</td>
      <td>-0.24452</td>
      <td>0.49508</td>
      <td>0.67672</td>
      <td>-0.24452</td>
      <td>0.50126</td>
      <td>0.80793</td>
      <td>-0.14017</td>
      <td>0.45994</td>
      <td>0.76263</td>
      <td>0.38882</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.47235</td>
      <td>0.35405</td>
      <td>-0.27132</td>
      <td>0.43616</td>
      <td>0.36120</td>
      <td>0.06497</td>
      <td>0.40082</td>
      <td>0.36315</td>
      <td>-0.39144</td>
      <td>0.36877</td>
      <td>...</td>
      <td>-0.22923</td>
      <td>0.49484</td>
      <td>0.67818</td>
      <td>-0.22923</td>
      <td>0.50130</td>
      <td>0.80790</td>
      <td>-0.10556</td>
      <td>0.46208</td>
      <td>0.76512</td>
      <td>0.36866</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.47178</td>
      <td>0.36335</td>
      <td>-0.27108</td>
      <td>0.43594</td>
      <td>0.37074</td>
      <td>0.05910</td>
      <td>0.39814</td>
      <td>0.36685</td>
      <td>-0.38447</td>
      <td>0.36630</td>
      <td>...</td>
      <td>-0.21474</td>
      <td>0.49490</td>
      <td>0.68284</td>
      <td>-0.21474</td>
      <td>0.50130</td>
      <td>0.80741</td>
      <td>-0.06284</td>
      <td>0.46238</td>
      <td>0.76504</td>
      <td>0.37661</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>303</th>
      <td>0.50127</td>
      <td>0.33220</td>
      <td>-0.24417</td>
      <td>0.44772</td>
      <td>0.32146</td>
      <td>0.04548</td>
      <td>0.50570</td>
      <td>0.43519</td>
      <td>-0.26322</td>
      <td>0.45301</td>
      <td>...</td>
      <td>-0.08132</td>
      <td>0.47837</td>
      <td>0.65792</td>
      <td>-0.08132</td>
      <td>0.49263</td>
      <td>0.79610</td>
      <td>-0.02790</td>
      <td>0.44132</td>
      <td>0.75840</td>
      <td>0.30814</td>
    </tr>
    <tr>
      <th>304</th>
      <td>0.50090</td>
      <td>0.33244</td>
      <td>-0.24131</td>
      <td>0.44699</td>
      <td>0.32222</td>
      <td>0.04832</td>
      <td>0.50575</td>
      <td>0.43528</td>
      <td>-0.26276</td>
      <td>0.45300</td>
      <td>...</td>
      <td>-0.08175</td>
      <td>0.47837</td>
      <td>0.65936</td>
      <td>-0.08175</td>
      <td>0.49260</td>
      <td>0.79626</td>
      <td>-0.02961</td>
      <td>0.44139</td>
      <td>0.75846</td>
      <td>0.31038</td>
    </tr>
    <tr>
      <th>305</th>
      <td>0.50063</td>
      <td>0.33248</td>
      <td>-0.24805</td>
      <td>0.44687</td>
      <td>0.32216</td>
      <td>0.04818</td>
      <td>0.50584</td>
      <td>0.43520</td>
      <td>-0.27052</td>
      <td>0.45310</td>
      <td>...</td>
      <td>-0.07840</td>
      <td>0.47854</td>
      <td>0.65954</td>
      <td>-0.07840</td>
      <td>0.49285</td>
      <td>0.79619</td>
      <td>-0.01996</td>
      <td>0.44140</td>
      <td>0.75699</td>
      <td>0.34168</td>
    </tr>
    <tr>
      <th>306</th>
      <td>0.50035</td>
      <td>0.33305</td>
      <td>-0.26292</td>
      <td>0.44740</td>
      <td>0.32495</td>
      <td>0.04585</td>
      <td>0.50612</td>
      <td>0.43597</td>
      <td>-0.29199</td>
      <td>0.45363</td>
      <td>...</td>
      <td>-0.07401</td>
      <td>0.47865</td>
      <td>0.66218</td>
      <td>-0.07401</td>
      <td>0.49324</td>
      <td>0.79669</td>
      <td>-0.00893</td>
      <td>0.44091</td>
      <td>0.75834</td>
      <td>0.33470</td>
    </tr>
    <tr>
      <th>307</th>
      <td>0.49995</td>
      <td>0.33302</td>
      <td>-0.26966</td>
      <td>0.44846</td>
      <td>0.32494</td>
      <td>0.04591</td>
      <td>0.50621</td>
      <td>0.43596</td>
      <td>-0.29721</td>
      <td>0.45436</td>
      <td>...</td>
      <td>-0.07531</td>
      <td>0.47906</td>
      <td>0.66521</td>
      <td>-0.07531</td>
      <td>0.49355</td>
      <td>0.79891</td>
      <td>-0.01350</td>
      <td>0.44142</td>
      <td>0.75850</td>
      <td>0.34924</td>
    </tr>
  </tbody>
</table>
<p>308 rows × 36 columns</p>
</div>




```python
sqaut_hand60_0 = pd.read_csv('datacsv\\sqaut_hand60_0.csv')
sqaut_hand60_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50930</td>
      <td>0.34447</td>
      <td>-0.17849</td>
      <td>0.43308</td>
      <td>0.36041</td>
      <td>0.04412</td>
      <td>0.49179</td>
      <td>0.35480</td>
      <td>-0.41553</td>
      <td>0.38487</td>
      <td>...</td>
      <td>-0.07298</td>
      <td>0.51492</td>
      <td>0.66982</td>
      <td>-0.07298</td>
      <td>0.52930</td>
      <td>0.78326</td>
      <td>0.07589</td>
      <td>0.43409</td>
      <td>0.76106</td>
      <td>0.38077</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50769</td>
      <td>0.34666</td>
      <td>-0.17997</td>
      <td>0.43281</td>
      <td>0.36738</td>
      <td>0.03598</td>
      <td>0.46390</td>
      <td>0.35656</td>
      <td>-0.36422</td>
      <td>0.38507</td>
      <td>...</td>
      <td>-0.12604</td>
      <td>0.51615</td>
      <td>0.67020</td>
      <td>-0.12604</td>
      <td>0.52930</td>
      <td>0.78437</td>
      <td>0.01205</td>
      <td>0.43407</td>
      <td>0.76234</td>
      <td>0.37497</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50450</td>
      <td>0.35191</td>
      <td>-0.20358</td>
      <td>0.43272</td>
      <td>0.37202</td>
      <td>0.02210</td>
      <td>0.44058</td>
      <td>0.36385</td>
      <td>-0.36709</td>
      <td>0.38528</td>
      <td>...</td>
      <td>-0.20355</td>
      <td>0.51651</td>
      <td>0.66873</td>
      <td>-0.20355</td>
      <td>0.52923</td>
      <td>0.78428</td>
      <td>-0.03882</td>
      <td>0.43406</td>
      <td>0.76244</td>
      <td>0.34589</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50406</td>
      <td>0.35398</td>
      <td>-0.19919</td>
      <td>0.43223</td>
      <td>0.37588</td>
      <td>0.02718</td>
      <td>0.44923</td>
      <td>0.36750</td>
      <td>-0.36256</td>
      <td>0.38531</td>
      <td>...</td>
      <td>-0.23177</td>
      <td>0.51678</td>
      <td>0.66812</td>
      <td>-0.23177</td>
      <td>0.52904</td>
      <td>0.78403</td>
      <td>-0.07621</td>
      <td>0.43408</td>
      <td>0.76251</td>
      <td>0.35683</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50394</td>
      <td>0.36147</td>
      <td>-0.18389</td>
      <td>0.43202</td>
      <td>0.38513</td>
      <td>0.03532</td>
      <td>0.44672</td>
      <td>0.36921</td>
      <td>-0.35808</td>
      <td>0.38535</td>
      <td>...</td>
      <td>-0.26527</td>
      <td>0.51686</td>
      <td>0.66721</td>
      <td>-0.26527</td>
      <td>0.52885</td>
      <td>0.78350</td>
      <td>-0.09574</td>
      <td>0.43399</td>
      <td>0.76270</td>
      <td>0.26743</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>295</th>
      <td>0.52978</td>
      <td>0.33294</td>
      <td>-0.13296</td>
      <td>0.44135</td>
      <td>0.32975</td>
      <td>-0.07730</td>
      <td>0.53748</td>
      <td>0.42753</td>
      <td>-0.09532</td>
      <td>0.42850</td>
      <td>...</td>
      <td>-0.01017</td>
      <td>0.51478</td>
      <td>0.66066</td>
      <td>-0.01017</td>
      <td>0.52544</td>
      <td>0.78357</td>
      <td>0.12875</td>
      <td>0.43402</td>
      <td>0.76003</td>
      <td>0.23222</td>
    </tr>
    <tr>
      <th>296</th>
      <td>0.53009</td>
      <td>0.33387</td>
      <td>-0.13330</td>
      <td>0.44133</td>
      <td>0.33100</td>
      <td>-0.07114</td>
      <td>0.53696</td>
      <td>0.42855</td>
      <td>-0.09707</td>
      <td>0.43023</td>
      <td>...</td>
      <td>-0.01810</td>
      <td>0.51487</td>
      <td>0.66078</td>
      <td>-0.01810</td>
      <td>0.52538</td>
      <td>0.78444</td>
      <td>0.12055</td>
      <td>0.43403</td>
      <td>0.76010</td>
      <td>0.26389</td>
    </tr>
    <tr>
      <th>297</th>
      <td>0.53018</td>
      <td>0.33430</td>
      <td>-0.13432</td>
      <td>0.44132</td>
      <td>0.33156</td>
      <td>-0.07064</td>
      <td>0.53673</td>
      <td>0.42872</td>
      <td>-0.10090</td>
      <td>0.43113</td>
      <td>...</td>
      <td>-0.02058</td>
      <td>0.51482</td>
      <td>0.66085</td>
      <td>-0.02058</td>
      <td>0.52528</td>
      <td>0.78510</td>
      <td>0.11798</td>
      <td>0.43419</td>
      <td>0.75980</td>
      <td>0.27854</td>
    </tr>
    <tr>
      <th>298</th>
      <td>0.53024</td>
      <td>0.33459</td>
      <td>-0.13479</td>
      <td>0.44131</td>
      <td>0.33187</td>
      <td>-0.07480</td>
      <td>0.53651</td>
      <td>0.42907</td>
      <td>-0.09824</td>
      <td>0.43143</td>
      <td>...</td>
      <td>-0.01820</td>
      <td>0.51477</td>
      <td>0.66089</td>
      <td>-0.01820</td>
      <td>0.52513</td>
      <td>0.78547</td>
      <td>0.12089</td>
      <td>0.43431</td>
      <td>0.75969</td>
      <td>0.27227</td>
    </tr>
    <tr>
      <th>299</th>
      <td>0.53018</td>
      <td>0.33463</td>
      <td>-0.13479</td>
      <td>0.44126</td>
      <td>0.33205</td>
      <td>-0.07151</td>
      <td>0.53638</td>
      <td>0.42918</td>
      <td>-0.09905</td>
      <td>0.43175</td>
      <td>...</td>
      <td>-0.01900</td>
      <td>0.51463</td>
      <td>0.66098</td>
      <td>-0.01900</td>
      <td>0.52501</td>
      <td>0.78559</td>
      <td>0.11887</td>
      <td>0.43433</td>
      <td>0.75970</td>
      <td>0.27155</td>
    </tr>
  </tbody>
</table>
<p>300 rows × 36 columns</p>
</div>




```python
sqaut_hand90_0 = pd.read_csv('datacsv\\sqaut_hand90_0.csv')
sqaut_hand90_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.49087</td>
      <td>0.33499</td>
      <td>-0.06445</td>
      <td>0.41259</td>
      <td>0.33056</td>
      <td>-0.05103</td>
      <td>0.51560</td>
      <td>0.38362</td>
      <td>-0.19755</td>
      <td>0.38939</td>
      <td>...</td>
      <td>-0.04110</td>
      <td>0.49230</td>
      <td>0.58667</td>
      <td>-0.04110</td>
      <td>0.50299</td>
      <td>0.67103</td>
      <td>0.15808</td>
      <td>0.41631</td>
      <td>0.68348</td>
      <td>0.09136</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.49087</td>
      <td>0.33466</td>
      <td>-0.10853</td>
      <td>0.41291</td>
      <td>0.33027</td>
      <td>-0.13544</td>
      <td>0.51555</td>
      <td>0.37894</td>
      <td>-0.30623</td>
      <td>0.38990</td>
      <td>...</td>
      <td>-0.02072</td>
      <td>0.49270</td>
      <td>0.58597</td>
      <td>-0.02072</td>
      <td>0.50329</td>
      <td>0.67108</td>
      <td>0.17748</td>
      <td>0.41653</td>
      <td>0.68348</td>
      <td>0.09493</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.49026</td>
      <td>0.33439</td>
      <td>-0.15481</td>
      <td>0.41365</td>
      <td>0.33041</td>
      <td>-0.16711</td>
      <td>0.50966</td>
      <td>0.36390</td>
      <td>-0.40821</td>
      <td>0.39004</td>
      <td>...</td>
      <td>0.00469</td>
      <td>0.49270</td>
      <td>0.58154</td>
      <td>0.00469</td>
      <td>0.50340</td>
      <td>0.67108</td>
      <td>0.20685</td>
      <td>0.41697</td>
      <td>0.68302</td>
      <td>0.03698</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.48988</td>
      <td>0.33420</td>
      <td>-0.15552</td>
      <td>0.41408</td>
      <td>0.33051</td>
      <td>-0.16744</td>
      <td>0.50777</td>
      <td>0.36079</td>
      <td>-0.40673</td>
      <td>0.39009</td>
      <td>...</td>
      <td>0.00696</td>
      <td>0.49269</td>
      <td>0.57978</td>
      <td>0.00696</td>
      <td>0.50350</td>
      <td>0.67108</td>
      <td>0.20866</td>
      <td>0.41729</td>
      <td>0.68269</td>
      <td>0.03211</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.48946</td>
      <td>0.33446</td>
      <td>-0.17080</td>
      <td>0.41465</td>
      <td>0.33184</td>
      <td>-0.17800</td>
      <td>0.50682</td>
      <td>0.35895</td>
      <td>-0.43915</td>
      <td>0.39715</td>
      <td>...</td>
      <td>-0.08482</td>
      <td>0.49203</td>
      <td>0.57303</td>
      <td>-0.08482</td>
      <td>0.50358</td>
      <td>0.67089</td>
      <td>0.10389</td>
      <td>0.41769</td>
      <td>0.68187</td>
      <td>0.01056</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>289</th>
      <td>0.49187</td>
      <td>0.33157</td>
      <td>-0.07808</td>
      <td>0.41276</td>
      <td>0.32795</td>
      <td>-0.08838</td>
      <td>0.49787</td>
      <td>0.40274</td>
      <td>-0.02898</td>
      <td>0.41101</td>
      <td>...</td>
      <td>0.03870</td>
      <td>0.49148</td>
      <td>0.56988</td>
      <td>0.03870</td>
      <td>0.50161</td>
      <td>0.66377</td>
      <td>0.17906</td>
      <td>0.41693</td>
      <td>0.67821</td>
      <td>0.11052</td>
    </tr>
    <tr>
      <th>290</th>
      <td>0.49174</td>
      <td>0.33158</td>
      <td>-0.07887</td>
      <td>0.41281</td>
      <td>0.32723</td>
      <td>-0.08878</td>
      <td>0.49829</td>
      <td>0.40320</td>
      <td>-0.03460</td>
      <td>0.41068</td>
      <td>...</td>
      <td>0.04904</td>
      <td>0.49147</td>
      <td>0.56975</td>
      <td>0.04904</td>
      <td>0.50161</td>
      <td>0.66380</td>
      <td>0.18266</td>
      <td>0.41686</td>
      <td>0.67822</td>
      <td>0.09522</td>
    </tr>
    <tr>
      <th>291</th>
      <td>0.49168</td>
      <td>0.33149</td>
      <td>-0.09559</td>
      <td>0.41285</td>
      <td>0.32721</td>
      <td>-0.10462</td>
      <td>0.49914</td>
      <td>0.40444</td>
      <td>-0.05019</td>
      <td>0.41001</td>
      <td>...</td>
      <td>0.05378</td>
      <td>0.49144</td>
      <td>0.56997</td>
      <td>0.05378</td>
      <td>0.50162</td>
      <td>0.66381</td>
      <td>0.20489</td>
      <td>0.41684</td>
      <td>0.67831</td>
      <td>0.10183</td>
    </tr>
    <tr>
      <th>292</th>
      <td>0.49167</td>
      <td>0.33162</td>
      <td>-0.11066</td>
      <td>0.41287</td>
      <td>0.32753</td>
      <td>-0.11264</td>
      <td>0.50103</td>
      <td>0.40469</td>
      <td>-0.06641</td>
      <td>0.40681</td>
      <td>...</td>
      <td>0.05245</td>
      <td>0.49145</td>
      <td>0.57022</td>
      <td>0.05245</td>
      <td>0.50162</td>
      <td>0.66384</td>
      <td>0.19636</td>
      <td>0.41685</td>
      <td>0.67843</td>
      <td>0.11006</td>
    </tr>
    <tr>
      <th>293</th>
      <td>0.49166</td>
      <td>0.33172</td>
      <td>-0.11282</td>
      <td>0.41287</td>
      <td>0.32775</td>
      <td>-0.11417</td>
      <td>0.50204</td>
      <td>0.40491</td>
      <td>-0.06934</td>
      <td>0.40542</td>
      <td>...</td>
      <td>0.05232</td>
      <td>0.49147</td>
      <td>0.57036</td>
      <td>0.05232</td>
      <td>0.50162</td>
      <td>0.66385</td>
      <td>0.19492</td>
      <td>0.41685</td>
      <td>0.67850</td>
      <td>0.11315</td>
    </tr>
  </tbody>
</table>
<p>294 rows × 36 columns</p>
</div>




```python
sqaut_hand105_0 = pd.read_csv('datacsv\\sqaut_hand105_0.csv')
sqaut_hand105_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.57061</td>
      <td>0.35923</td>
      <td>0.04753</td>
      <td>0.49068</td>
      <td>0.34916</td>
      <td>-0.16430</td>
      <td>0.61764</td>
      <td>0.37829</td>
      <td>-0.05890</td>
      <td>0.51434</td>
      <td>...</td>
      <td>0.12697</td>
      <td>0.56113</td>
      <td>0.65912</td>
      <td>0.12697</td>
      <td>0.56500</td>
      <td>0.76243</td>
      <td>0.33212</td>
      <td>0.47298</td>
      <td>0.78797</td>
      <td>-0.00176</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.57060</td>
      <td>0.36134</td>
      <td>0.04818</td>
      <td>0.49119</td>
      <td>0.35009</td>
      <td>-0.15027</td>
      <td>0.62177</td>
      <td>0.37788</td>
      <td>-0.05018</td>
      <td>0.51655</td>
      <td>...</td>
      <td>0.04403</td>
      <td>0.56416</td>
      <td>0.65549</td>
      <td>0.04403</td>
      <td>0.56417</td>
      <td>0.76202</td>
      <td>0.18056</td>
      <td>0.47295</td>
      <td>0.78884</td>
      <td>0.08630</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.57074</td>
      <td>0.36770</td>
      <td>0.03208</td>
      <td>0.49120</td>
      <td>0.35618</td>
      <td>-0.15021</td>
      <td>0.62245</td>
      <td>0.37822</td>
      <td>-0.08643</td>
      <td>0.52064</td>
      <td>...</td>
      <td>0.00844</td>
      <td>0.56727</td>
      <td>0.65477</td>
      <td>0.00844</td>
      <td>0.56416</td>
      <td>0.76209</td>
      <td>0.15192</td>
      <td>0.47295</td>
      <td>0.78880</td>
      <td>0.05481</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.57080</td>
      <td>0.36991</td>
      <td>0.03089</td>
      <td>0.49125</td>
      <td>0.35850</td>
      <td>-0.15223</td>
      <td>0.62236</td>
      <td>0.37862</td>
      <td>-0.08628</td>
      <td>0.52251</td>
      <td>...</td>
      <td>-0.01008</td>
      <td>0.56924</td>
      <td>0.65462</td>
      <td>-0.01008</td>
      <td>0.56423</td>
      <td>0.76206</td>
      <td>0.13949</td>
      <td>0.47297</td>
      <td>0.78823</td>
      <td>0.00691</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.57162</td>
      <td>0.37655</td>
      <td>0.02078</td>
      <td>0.49125</td>
      <td>0.36500</td>
      <td>-0.15133</td>
      <td>0.62284</td>
      <td>0.37930</td>
      <td>-0.11920</td>
      <td>0.52401</td>
      <td>...</td>
      <td>-0.15311</td>
      <td>0.57046</td>
      <td>0.65458</td>
      <td>-0.15311</td>
      <td>0.56477</td>
      <td>0.76192</td>
      <td>0.01153</td>
      <td>0.47298</td>
      <td>0.78541</td>
      <td>-0.11969</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>295</th>
      <td>0.56018</td>
      <td>0.33175</td>
      <td>-0.02830</td>
      <td>0.47488</td>
      <td>0.33021</td>
      <td>-0.11981</td>
      <td>0.57066</td>
      <td>0.42580</td>
      <td>0.03710</td>
      <td>0.46441</td>
      <td>...</td>
      <td>0.10896</td>
      <td>0.55428</td>
      <td>0.65062</td>
      <td>0.10896</td>
      <td>0.56541</td>
      <td>0.76404</td>
      <td>0.28751</td>
      <td>0.47683</td>
      <td>0.78157</td>
      <td>0.09235</td>
    </tr>
    <tr>
      <th>296</th>
      <td>0.56020</td>
      <td>0.33316</td>
      <td>-0.03396</td>
      <td>0.47440</td>
      <td>0.33100</td>
      <td>-0.13014</td>
      <td>0.57020</td>
      <td>0.42603</td>
      <td>0.03130</td>
      <td>0.46494</td>
      <td>...</td>
      <td>0.12494</td>
      <td>0.55443</td>
      <td>0.64943</td>
      <td>0.12494</td>
      <td>0.56524</td>
      <td>0.76368</td>
      <td>0.31176</td>
      <td>0.47696</td>
      <td>0.78168</td>
      <td>0.09227</td>
    </tr>
    <tr>
      <th>297</th>
      <td>0.56015</td>
      <td>0.33326</td>
      <td>-0.04854</td>
      <td>0.47428</td>
      <td>0.33134</td>
      <td>-0.14022</td>
      <td>0.56984</td>
      <td>0.42620</td>
      <td>0.02625</td>
      <td>0.46530</td>
      <td>...</td>
      <td>0.12333</td>
      <td>0.55452</td>
      <td>0.64784</td>
      <td>0.12333</td>
      <td>0.56516</td>
      <td>0.76364</td>
      <td>0.29920</td>
      <td>0.47727</td>
      <td>0.78164</td>
      <td>0.08234</td>
    </tr>
    <tr>
      <th>298</th>
      <td>0.56016</td>
      <td>0.33317</td>
      <td>-0.04781</td>
      <td>0.47425</td>
      <td>0.33128</td>
      <td>-0.13937</td>
      <td>0.56978</td>
      <td>0.42628</td>
      <td>0.02519</td>
      <td>0.46555</td>
      <td>...</td>
      <td>0.12568</td>
      <td>0.55462</td>
      <td>0.64698</td>
      <td>0.12568</td>
      <td>0.56511</td>
      <td>0.76303</td>
      <td>0.29977</td>
      <td>0.47726</td>
      <td>0.78174</td>
      <td>0.07198</td>
    </tr>
    <tr>
      <th>299</th>
      <td>0.56023</td>
      <td>0.33332</td>
      <td>-0.04990</td>
      <td>0.47429</td>
      <td>0.33132</td>
      <td>-0.14204</td>
      <td>0.57004</td>
      <td>0.42645</td>
      <td>0.02397</td>
      <td>0.46571</td>
      <td>...</td>
      <td>0.11803</td>
      <td>0.55466</td>
      <td>0.64691</td>
      <td>0.11803</td>
      <td>0.56512</td>
      <td>0.76292</td>
      <td>0.29446</td>
      <td>0.47724</td>
      <td>0.78182</td>
      <td>0.07393</td>
    </tr>
  </tbody>
</table>
<p>300 rows × 36 columns</p>
</div>




```python
sqaut_hand135_0 = pd.read_csv('datacsv\\sqaut_hand135_0.csv')
sqaut_hand135_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.57122</td>
      <td>0.35223</td>
      <td>0.06053</td>
      <td>0.52231</td>
      <td>0.34176</td>
      <td>-0.18820</td>
      <td>0.63078</td>
      <td>0.35855</td>
      <td>0.10330</td>
      <td>0.58991</td>
      <td>...</td>
      <td>0.01709</td>
      <td>0.55916</td>
      <td>0.71091</td>
      <td>0.01709</td>
      <td>0.53948</td>
      <td>0.74959</td>
      <td>0.31225</td>
      <td>0.49859</td>
      <td>0.80558</td>
      <td>0.07970</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.57118</td>
      <td>0.35504</td>
      <td>0.05716</td>
      <td>0.52277</td>
      <td>0.34491</td>
      <td>-0.20218</td>
      <td>0.63301</td>
      <td>0.35899</td>
      <td>0.10238</td>
      <td>0.59105</td>
      <td>...</td>
      <td>0.08974</td>
      <td>0.56035</td>
      <td>0.66577</td>
      <td>0.08974</td>
      <td>0.53936</td>
      <td>0.75311</td>
      <td>0.28320</td>
      <td>0.49856</td>
      <td>0.80481</td>
      <td>0.12335</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.57080</td>
      <td>0.36174</td>
      <td>0.05338</td>
      <td>0.52484</td>
      <td>0.35052</td>
      <td>-0.22487</td>
      <td>0.63424</td>
      <td>0.36147</td>
      <td>0.11559</td>
      <td>0.59430</td>
      <td>...</td>
      <td>0.08832</td>
      <td>0.56170</td>
      <td>0.67047</td>
      <td>0.08832</td>
      <td>0.53562</td>
      <td>0.75377</td>
      <td>0.28899</td>
      <td>0.49848</td>
      <td>0.80475</td>
      <td>0.15073</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.56928</td>
      <td>0.36248</td>
      <td>0.05189</td>
      <td>0.52510</td>
      <td>0.35469</td>
      <td>-0.22668</td>
      <td>0.63427</td>
      <td>0.36104</td>
      <td>0.11789</td>
      <td>0.59528</td>
      <td>...</td>
      <td>0.08804</td>
      <td>0.56173</td>
      <td>0.66987</td>
      <td>0.08804</td>
      <td>0.53543</td>
      <td>0.75470</td>
      <td>0.29359</td>
      <td>0.49848</td>
      <td>0.80467</td>
      <td>0.14923</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.56856</td>
      <td>0.36838</td>
      <td>0.05001</td>
      <td>0.52622</td>
      <td>0.36307</td>
      <td>-0.23625</td>
      <td>0.63349</td>
      <td>0.36380</td>
      <td>0.12663</td>
      <td>0.59902</td>
      <td>...</td>
      <td>0.10271</td>
      <td>0.56185</td>
      <td>0.66719</td>
      <td>0.10271</td>
      <td>0.53591</td>
      <td>0.75617</td>
      <td>0.30638</td>
      <td>0.49828</td>
      <td>0.80462</td>
      <td>0.16888</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>303</th>
      <td>0.55254</td>
      <td>0.31762</td>
      <td>0.05499</td>
      <td>0.50598</td>
      <td>0.32189</td>
      <td>-0.25189</td>
      <td>0.54185</td>
      <td>0.41716</td>
      <td>0.08140</td>
      <td>0.49605</td>
      <td>...</td>
      <td>0.22453</td>
      <td>0.55513</td>
      <td>0.64002</td>
      <td>0.22453</td>
      <td>0.55883</td>
      <td>0.75795</td>
      <td>0.38788</td>
      <td>0.50264</td>
      <td>0.80299</td>
      <td>-0.02011</td>
    </tr>
    <tr>
      <th>304</th>
      <td>0.55264</td>
      <td>0.31708</td>
      <td>0.05290</td>
      <td>0.50643</td>
      <td>0.32152</td>
      <td>-0.25120</td>
      <td>0.54179</td>
      <td>0.41729</td>
      <td>0.08026</td>
      <td>0.49603</td>
      <td>...</td>
      <td>0.22285</td>
      <td>0.55517</td>
      <td>0.64002</td>
      <td>0.22285</td>
      <td>0.55875</td>
      <td>0.75792</td>
      <td>0.37930</td>
      <td>0.50325</td>
      <td>0.80289</td>
      <td>-0.02385</td>
    </tr>
    <tr>
      <th>305</th>
      <td>0.55291</td>
      <td>0.31649</td>
      <td>0.04826</td>
      <td>0.50649</td>
      <td>0.32136</td>
      <td>-0.25314</td>
      <td>0.54180</td>
      <td>0.41726</td>
      <td>0.07973</td>
      <td>0.49560</td>
      <td>...</td>
      <td>0.22266</td>
      <td>0.55527</td>
      <td>0.64003</td>
      <td>0.22266</td>
      <td>0.55873</td>
      <td>0.75778</td>
      <td>0.37919</td>
      <td>0.50297</td>
      <td>0.80308</td>
      <td>-0.02288</td>
    </tr>
    <tr>
      <th>306</th>
      <td>0.55293</td>
      <td>0.31823</td>
      <td>0.06007</td>
      <td>0.50592</td>
      <td>0.32296</td>
      <td>-0.23977</td>
      <td>0.54299</td>
      <td>0.41784</td>
      <td>0.09312</td>
      <td>0.49519</td>
      <td>...</td>
      <td>0.20378</td>
      <td>0.55557</td>
      <td>0.64222</td>
      <td>0.20378</td>
      <td>0.55867</td>
      <td>0.76100</td>
      <td>0.35249</td>
      <td>0.50272</td>
      <td>0.80398</td>
      <td>-0.02098</td>
    </tr>
    <tr>
      <th>307</th>
      <td>0.55294</td>
      <td>0.31822</td>
      <td>0.05755</td>
      <td>0.50598</td>
      <td>0.32267</td>
      <td>-0.24703</td>
      <td>0.54299</td>
      <td>0.41785</td>
      <td>0.09052</td>
      <td>0.49499</td>
      <td>...</td>
      <td>0.22374</td>
      <td>0.55555</td>
      <td>0.64235</td>
      <td>0.22374</td>
      <td>0.55876</td>
      <td>0.76087</td>
      <td>0.38876</td>
      <td>0.50277</td>
      <td>0.80405</td>
      <td>-0.01348</td>
    </tr>
  </tbody>
</table>
<p>308 rows × 36 columns</p>
</div>




```python
sqaut_hand155_0 = pd.read_csv('datacsv\\sqaut_hand155_0.csv')
sqaut_hand155_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54330</td>
      <td>0.36512</td>
      <td>0.04931</td>
      <td>0.53294</td>
      <td>0.37755</td>
      <td>-0.26638</td>
      <td>0.56181</td>
      <td>0.36107</td>
      <td>0.24553</td>
      <td>0.59309</td>
      <td>...</td>
      <td>0.20864</td>
      <td>0.53848</td>
      <td>0.57390</td>
      <td>0.20864</td>
      <td>0.53435</td>
      <td>0.64444</td>
      <td>0.41966</td>
      <td>0.49341</td>
      <td>0.68756</td>
      <td>0.19903</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54397</td>
      <td>0.37094</td>
      <td>0.01764</td>
      <td>0.53165</td>
      <td>0.37857</td>
      <td>-0.27941</td>
      <td>0.56802</td>
      <td>0.36813</td>
      <td>0.17810</td>
      <td>0.59258</td>
      <td>...</td>
      <td>0.16795</td>
      <td>0.53859</td>
      <td>0.56629</td>
      <td>0.16795</td>
      <td>0.53421</td>
      <td>0.64996</td>
      <td>0.37613</td>
      <td>0.49336</td>
      <td>0.69156</td>
      <td>0.07961</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54487</td>
      <td>0.37694</td>
      <td>-0.00797</td>
      <td>0.52987</td>
      <td>0.38565</td>
      <td>-0.30332</td>
      <td>0.55957</td>
      <td>0.38908</td>
      <td>0.19064</td>
      <td>0.59164</td>
      <td>...</td>
      <td>0.18359</td>
      <td>0.53878</td>
      <td>0.56596</td>
      <td>0.18359</td>
      <td>0.53401</td>
      <td>0.65371</td>
      <td>0.41909</td>
      <td>0.49283</td>
      <td>0.69189</td>
      <td>-0.01502</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54556</td>
      <td>0.37785</td>
      <td>-0.02195</td>
      <td>0.52886</td>
      <td>0.38852</td>
      <td>-0.31626</td>
      <td>0.55842</td>
      <td>0.38366</td>
      <td>0.17813</td>
      <td>0.59023</td>
      <td>...</td>
      <td>0.16455</td>
      <td>0.53889</td>
      <td>0.56459</td>
      <td>0.16455</td>
      <td>0.53372</td>
      <td>0.65463</td>
      <td>0.39053</td>
      <td>0.49215</td>
      <td>0.69213</td>
      <td>0.00698</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54810</td>
      <td>0.38489</td>
      <td>-0.01643</td>
      <td>0.52870</td>
      <td>0.39365</td>
      <td>-0.25510</td>
      <td>0.59175</td>
      <td>0.38984</td>
      <td>0.09492</td>
      <td>0.59027</td>
      <td>...</td>
      <td>0.00187</td>
      <td>0.54014</td>
      <td>0.56521</td>
      <td>0.00187</td>
      <td>0.53326</td>
      <td>0.65643</td>
      <td>0.18813</td>
      <td>0.49136</td>
      <td>0.69087</td>
      <td>-0.19392</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>450</th>
      <td>0.53374</td>
      <td>0.32545</td>
      <td>0.09007</td>
      <td>0.51514</td>
      <td>0.33072</td>
      <td>-0.16958</td>
      <td>0.55016</td>
      <td>0.38865</td>
      <td>0.02963</td>
      <td>0.53459</td>
      <td>...</td>
      <td>0.20843</td>
      <td>0.53778</td>
      <td>0.56788</td>
      <td>0.20843</td>
      <td>0.52903</td>
      <td>0.65445</td>
      <td>0.32784</td>
      <td>0.49266</td>
      <td>0.68590</td>
      <td>-0.01098</td>
    </tr>
    <tr>
      <th>451</th>
      <td>0.53373</td>
      <td>0.32564</td>
      <td>0.09614</td>
      <td>0.51642</td>
      <td>0.33059</td>
      <td>-0.16694</td>
      <td>0.55253</td>
      <td>0.38621</td>
      <td>0.03535</td>
      <td>0.54010</td>
      <td>...</td>
      <td>0.20374</td>
      <td>0.53773</td>
      <td>0.56762</td>
      <td>0.20374</td>
      <td>0.52933</td>
      <td>0.65384</td>
      <td>0.32006</td>
      <td>0.49283</td>
      <td>0.68599</td>
      <td>-0.00855</td>
    </tr>
    <tr>
      <th>452</th>
      <td>0.53190</td>
      <td>0.32534</td>
      <td>0.10067</td>
      <td>0.51954</td>
      <td>0.32938</td>
      <td>-0.16661</td>
      <td>0.55253</td>
      <td>0.38406</td>
      <td>0.04121</td>
      <td>0.54962</td>
      <td>...</td>
      <td>0.20309</td>
      <td>0.53729</td>
      <td>0.56668</td>
      <td>0.20309</td>
      <td>0.52930</td>
      <td>0.65298</td>
      <td>0.31948</td>
      <td>0.49278</td>
      <td>0.68601</td>
      <td>-0.01630</td>
    </tr>
    <tr>
      <th>453</th>
      <td>0.53181</td>
      <td>0.32488</td>
      <td>0.09989</td>
      <td>0.52096</td>
      <td>0.32903</td>
      <td>-0.16611</td>
      <td>0.55287</td>
      <td>0.38330</td>
      <td>0.03861</td>
      <td>0.54769</td>
      <td>...</td>
      <td>0.20295</td>
      <td>0.53695</td>
      <td>0.56648</td>
      <td>0.20295</td>
      <td>0.52928</td>
      <td>0.65251</td>
      <td>0.31959</td>
      <td>0.49256</td>
      <td>0.68606</td>
      <td>-0.01406</td>
    </tr>
    <tr>
      <th>454</th>
      <td>0.53200</td>
      <td>0.32693</td>
      <td>0.09824</td>
      <td>0.52073</td>
      <td>0.33006</td>
      <td>-0.16726</td>
      <td>0.55684</td>
      <td>0.37839</td>
      <td>0.03929</td>
      <td>0.55849</td>
      <td>...</td>
      <td>0.19686</td>
      <td>0.53680</td>
      <td>0.56737</td>
      <td>0.19686</td>
      <td>0.53097</td>
      <td>0.65262</td>
      <td>0.30877</td>
      <td>0.49255</td>
      <td>0.68688</td>
      <td>-0.00759</td>
    </tr>
  </tbody>
</table>
<p>455 rows × 36 columns</p>
</div>




```python
sqaut_hand180_0 = pd.read_csv('datacsv\\sqaut_hand180_0.csv')
sqaut_hand180_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.47584</td>
      <td>0.38125</td>
      <td>0.10461</td>
      <td>0.46958</td>
      <td>0.38192</td>
      <td>-0.22159</td>
      <td>0.53454</td>
      <td>0.38629</td>
      <td>0.18653</td>
      <td>0.53784</td>
      <td>...</td>
      <td>0.17109</td>
      <td>0.45254</td>
      <td>0.66297</td>
      <td>0.17109</td>
      <td>0.45104</td>
      <td>0.77419</td>
      <td>0.27364</td>
      <td>0.45424</td>
      <td>0.78784</td>
      <td>0.06319</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.47348</td>
      <td>0.38255</td>
      <td>0.10025</td>
      <td>0.46958</td>
      <td>0.38448</td>
      <td>-0.21798</td>
      <td>0.52967</td>
      <td>0.38590</td>
      <td>0.17346</td>
      <td>0.53403</td>
      <td>...</td>
      <td>0.18205</td>
      <td>0.45254</td>
      <td>0.66296</td>
      <td>0.18205</td>
      <td>0.45174</td>
      <td>0.77369</td>
      <td>0.29629</td>
      <td>0.45430</td>
      <td>0.78713</td>
      <td>0.09070</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.47340</td>
      <td>0.38739</td>
      <td>0.09108</td>
      <td>0.47021</td>
      <td>0.38985</td>
      <td>-0.22278</td>
      <td>0.52957</td>
      <td>0.38680</td>
      <td>0.15031</td>
      <td>0.53415</td>
      <td>...</td>
      <td>0.18346</td>
      <td>0.45241</td>
      <td>0.66838</td>
      <td>0.18346</td>
      <td>0.45175</td>
      <td>0.77299</td>
      <td>0.29747</td>
      <td>0.45435</td>
      <td>0.78636</td>
      <td>0.09023</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.47373</td>
      <td>0.39014</td>
      <td>0.08886</td>
      <td>0.47034</td>
      <td>0.39094</td>
      <td>-0.22600</td>
      <td>0.52992</td>
      <td>0.38712</td>
      <td>0.15256</td>
      <td>0.53423</td>
      <td>...</td>
      <td>0.19252</td>
      <td>0.45282</td>
      <td>0.66802</td>
      <td>0.19252</td>
      <td>0.45176</td>
      <td>0.77267</td>
      <td>0.31401</td>
      <td>0.45429</td>
      <td>0.78635</td>
      <td>0.11026</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.47380</td>
      <td>0.39501</td>
      <td>0.08711</td>
      <td>0.47173</td>
      <td>0.39660</td>
      <td>-0.22571</td>
      <td>0.53160</td>
      <td>0.38940</td>
      <td>0.14262</td>
      <td>0.53608</td>
      <td>...</td>
      <td>0.19178</td>
      <td>0.45461</td>
      <td>0.66839</td>
      <td>0.19178</td>
      <td>0.45195</td>
      <td>0.77255</td>
      <td>0.31103</td>
      <td>0.45418</td>
      <td>0.78634</td>
      <td>0.10736</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>230</th>
      <td>0.45435</td>
      <td>0.36214</td>
      <td>0.09793</td>
      <td>0.45375</td>
      <td>0.36191</td>
      <td>-0.22342</td>
      <td>0.45196</td>
      <td>0.45544</td>
      <td>0.10595</td>
      <td>0.45049</td>
      <td>...</td>
      <td>0.18734</td>
      <td>0.45879</td>
      <td>0.65352</td>
      <td>0.18734</td>
      <td>0.45042</td>
      <td>0.76111</td>
      <td>0.30643</td>
      <td>0.45471</td>
      <td>0.77996</td>
      <td>0.09990</td>
    </tr>
    <tr>
      <th>231</th>
      <td>0.45378</td>
      <td>0.36212</td>
      <td>0.09799</td>
      <td>0.45378</td>
      <td>0.36200</td>
      <td>-0.22308</td>
      <td>0.45223</td>
      <td>0.45555</td>
      <td>0.10618</td>
      <td>0.45216</td>
      <td>...</td>
      <td>0.18462</td>
      <td>0.45864</td>
      <td>0.65329</td>
      <td>0.18462</td>
      <td>0.44977</td>
      <td>0.76079</td>
      <td>0.30100</td>
      <td>0.45488</td>
      <td>0.77993</td>
      <td>0.09682</td>
    </tr>
    <tr>
      <th>232</th>
      <td>0.45331</td>
      <td>0.36216</td>
      <td>0.09846</td>
      <td>0.45381</td>
      <td>0.36236</td>
      <td>-0.22726</td>
      <td>0.45233</td>
      <td>0.45610</td>
      <td>0.10869</td>
      <td>0.45370</td>
      <td>...</td>
      <td>0.18514</td>
      <td>0.45828</td>
      <td>0.65352</td>
      <td>0.18514</td>
      <td>0.44950</td>
      <td>0.76080</td>
      <td>0.30357</td>
      <td>0.45500</td>
      <td>0.77981</td>
      <td>0.09671</td>
    </tr>
    <tr>
      <th>233</th>
      <td>0.45306</td>
      <td>0.36220</td>
      <td>0.10000</td>
      <td>0.45382</td>
      <td>0.36262</td>
      <td>-0.22791</td>
      <td>0.45243</td>
      <td>0.45644</td>
      <td>0.11183</td>
      <td>0.45505</td>
      <td>...</td>
      <td>0.18518</td>
      <td>0.45809</td>
      <td>0.65363</td>
      <td>0.18518</td>
      <td>0.44934</td>
      <td>0.76081</td>
      <td>0.30359</td>
      <td>0.45503</td>
      <td>0.77977</td>
      <td>0.09480</td>
    </tr>
    <tr>
      <th>234</th>
      <td>0.45200</td>
      <td>0.36223</td>
      <td>0.09795</td>
      <td>0.45475</td>
      <td>0.36299</td>
      <td>-0.22796</td>
      <td>0.45262</td>
      <td>0.45686</td>
      <td>0.11517</td>
      <td>0.46245</td>
      <td>...</td>
      <td>0.17479</td>
      <td>0.45776</td>
      <td>0.65238</td>
      <td>0.17479</td>
      <td>0.44909</td>
      <td>0.76082</td>
      <td>0.28550</td>
      <td>0.45498</td>
      <td>0.77998</td>
      <td>0.07842</td>
    </tr>
  </tbody>
</table>
<p>235 rows × 36 columns</p>
</div>




```python
sqaut_0_0 = pd.read_csv('datacsv\\sqaut_0_0.csv')
sqaut_0_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.43990</td>
      <td>0.36163</td>
      <td>-0.18514</td>
      <td>0.44356</td>
      <td>0.35883</td>
      <td>0.08377</td>
      <td>0.38182</td>
      <td>0.38254</td>
      <td>-0.14733</td>
      <td>0.39673</td>
      <td>...</td>
      <td>-0.02525</td>
      <td>0.46015</td>
      <td>0.60368</td>
      <td>-0.02525</td>
      <td>0.46743</td>
      <td>0.71228</td>
      <td>0.05270</td>
      <td>0.47113</td>
      <td>0.69062</td>
      <td>0.29616</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.43984</td>
      <td>0.36479</td>
      <td>-0.17854</td>
      <td>0.44295</td>
      <td>0.36461</td>
      <td>0.08254</td>
      <td>0.38235</td>
      <td>0.38492</td>
      <td>-0.14783</td>
      <td>0.39405</td>
      <td>...</td>
      <td>-0.05261</td>
      <td>0.45894</td>
      <td>0.60252</td>
      <td>-0.05261</td>
      <td>0.46686</td>
      <td>0.71211</td>
      <td>-0.00004</td>
      <td>0.47158</td>
      <td>0.69226</td>
      <td>0.26324</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.43984</td>
      <td>0.37545</td>
      <td>-0.17888</td>
      <td>0.44308</td>
      <td>0.37089</td>
      <td>0.08447</td>
      <td>0.38234</td>
      <td>0.38998</td>
      <td>-0.15903</td>
      <td>0.39479</td>
      <td>...</td>
      <td>-0.06733</td>
      <td>0.45823</td>
      <td>0.60254</td>
      <td>-0.06733</td>
      <td>0.46685</td>
      <td>0.71211</td>
      <td>-0.02918</td>
      <td>0.47193</td>
      <td>0.69419</td>
      <td>0.23552</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.43987</td>
      <td>0.38340</td>
      <td>-0.17686</td>
      <td>0.44308</td>
      <td>0.37698</td>
      <td>0.08450</td>
      <td>0.38072</td>
      <td>0.39820</td>
      <td>-0.15684</td>
      <td>0.39537</td>
      <td>...</td>
      <td>-0.07739</td>
      <td>0.45621</td>
      <td>0.60226</td>
      <td>-0.07739</td>
      <td>0.46681</td>
      <td>0.71181</td>
      <td>-0.05442</td>
      <td>0.47317</td>
      <td>0.69411</td>
      <td>0.25934</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.43987</td>
      <td>0.39031</td>
      <td>-0.16195</td>
      <td>0.44225</td>
      <td>0.38398</td>
      <td>0.09534</td>
      <td>0.38123</td>
      <td>0.40467</td>
      <td>-0.14575</td>
      <td>0.39581</td>
      <td>...</td>
      <td>-0.12448</td>
      <td>0.45459</td>
      <td>0.60130</td>
      <td>-0.12448</td>
      <td>0.46726</td>
      <td>0.71045</td>
      <td>-0.13443</td>
      <td>0.47381</td>
      <td>0.69254</td>
      <td>0.23128</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>320</th>
      <td>0.44946</td>
      <td>0.32710</td>
      <td>-0.22866</td>
      <td>0.45053</td>
      <td>0.32531</td>
      <td>0.03519</td>
      <td>0.46550</td>
      <td>0.41173</td>
      <td>-0.24509</td>
      <td>0.45889</td>
      <td>...</td>
      <td>-0.01623</td>
      <td>0.45837</td>
      <td>0.59488</td>
      <td>-0.01623</td>
      <td>0.46657</td>
      <td>0.70902</td>
      <td>0.06334</td>
      <td>0.46686</td>
      <td>0.68862</td>
      <td>0.22734</td>
    </tr>
    <tr>
      <th>321</th>
      <td>0.44929</td>
      <td>0.32715</td>
      <td>-0.23369</td>
      <td>0.45053</td>
      <td>0.32522</td>
      <td>0.03138</td>
      <td>0.46574</td>
      <td>0.41178</td>
      <td>-0.25245</td>
      <td>0.45876</td>
      <td>...</td>
      <td>-0.01742</td>
      <td>0.45790</td>
      <td>0.59557</td>
      <td>-0.01742</td>
      <td>0.46662</td>
      <td>0.70926</td>
      <td>0.06234</td>
      <td>0.46730</td>
      <td>0.68880</td>
      <td>0.23178</td>
    </tr>
    <tr>
      <th>322</th>
      <td>0.44928</td>
      <td>0.32681</td>
      <td>-0.23106</td>
      <td>0.45053</td>
      <td>0.32495</td>
      <td>0.03355</td>
      <td>0.46563</td>
      <td>0.41190</td>
      <td>-0.25003</td>
      <td>0.45865</td>
      <td>...</td>
      <td>-0.01975</td>
      <td>0.45788</td>
      <td>0.59562</td>
      <td>-0.01975</td>
      <td>0.46702</td>
      <td>0.70927</td>
      <td>0.05875</td>
      <td>0.46767</td>
      <td>0.68883</td>
      <td>0.22914</td>
    </tr>
    <tr>
      <th>323</th>
      <td>0.44900</td>
      <td>0.32688</td>
      <td>-0.23307</td>
      <td>0.45066</td>
      <td>0.32481</td>
      <td>0.03381</td>
      <td>0.46536</td>
      <td>0.41205</td>
      <td>-0.25105</td>
      <td>0.45863</td>
      <td>...</td>
      <td>-0.01997</td>
      <td>0.45789</td>
      <td>0.59600</td>
      <td>-0.01997</td>
      <td>0.46721</td>
      <td>0.71003</td>
      <td>0.05906</td>
      <td>0.46787</td>
      <td>0.69007</td>
      <td>0.23184</td>
    </tr>
    <tr>
      <th>324</th>
      <td>0.44845</td>
      <td>0.32619</td>
      <td>-0.21919</td>
      <td>0.45064</td>
      <td>0.32474</td>
      <td>0.04001</td>
      <td>0.46335</td>
      <td>0.41268</td>
      <td>-0.23707</td>
      <td>0.45861</td>
      <td>...</td>
      <td>-0.03053</td>
      <td>0.45748</td>
      <td>0.59477</td>
      <td>-0.03053</td>
      <td>0.46722</td>
      <td>0.70925</td>
      <td>0.03698</td>
      <td>0.46691</td>
      <td>0.68967</td>
      <td>0.21314</td>
    </tr>
  </tbody>
</table>
<p>325 rows × 36 columns</p>
</div>




```python
sqaut_25_0 = pd.read_csv('datacsv\\sqaut_25_0.csv')
sqaut_25_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.48449</td>
      <td>0.33991</td>
      <td>-0.20386</td>
      <td>0.48155</td>
      <td>0.34521</td>
      <td>0.10912</td>
      <td>0.44641</td>
      <td>0.39149</td>
      <td>-0.20381</td>
      <td>0.45616</td>
      <td>...</td>
      <td>-0.08631</td>
      <td>0.49881</td>
      <td>0.66642</td>
      <td>-0.08631</td>
      <td>0.49931</td>
      <td>0.80085</td>
      <td>-0.04300</td>
      <td>0.50187</td>
      <td>0.78402</td>
      <td>0.25501</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.48351</td>
      <td>0.34473</td>
      <td>-0.20449</td>
      <td>0.48183</td>
      <td>0.34961</td>
      <td>0.11577</td>
      <td>0.44050</td>
      <td>0.39160</td>
      <td>-0.18875</td>
      <td>0.45554</td>
      <td>...</td>
      <td>-0.08508</td>
      <td>0.49879</td>
      <td>0.66834</td>
      <td>-0.08508</td>
      <td>0.49951</td>
      <td>0.80145</td>
      <td>-0.04260</td>
      <td>0.50228</td>
      <td>0.78470</td>
      <td>0.27183</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.48175</td>
      <td>0.35181</td>
      <td>-0.22939</td>
      <td>0.48196</td>
      <td>0.35146</td>
      <td>0.10334</td>
      <td>0.44175</td>
      <td>0.39419</td>
      <td>-0.23545</td>
      <td>0.45610</td>
      <td>...</td>
      <td>-0.07102</td>
      <td>0.50032</td>
      <td>0.67198</td>
      <td>-0.07102</td>
      <td>0.50078</td>
      <td>0.80140</td>
      <td>-0.00245</td>
      <td>0.50194</td>
      <td>0.78475</td>
      <td>0.26126</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.48096</td>
      <td>0.35300</td>
      <td>-0.22233</td>
      <td>0.48204</td>
      <td>0.35249</td>
      <td>0.10391</td>
      <td>0.44258</td>
      <td>0.39539</td>
      <td>-0.25713</td>
      <td>0.45854</td>
      <td>...</td>
      <td>-0.07692</td>
      <td>0.50082</td>
      <td>0.67269</td>
      <td>-0.07692</td>
      <td>0.50087</td>
      <td>0.79975</td>
      <td>-0.00053</td>
      <td>0.50075</td>
      <td>0.78474</td>
      <td>0.21130</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.47939</td>
      <td>0.35881</td>
      <td>-0.22146</td>
      <td>0.48200</td>
      <td>0.35987</td>
      <td>0.12947</td>
      <td>0.44003</td>
      <td>0.40022</td>
      <td>-0.23111</td>
      <td>0.45173</td>
      <td>...</td>
      <td>-0.10344</td>
      <td>0.50127</td>
      <td>0.67831</td>
      <td>-0.10344</td>
      <td>0.50036</td>
      <td>0.79920</td>
      <td>0.01506</td>
      <td>0.49962</td>
      <td>0.78585</td>
      <td>0.22077</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>448</th>
      <td>0.50212</td>
      <td>0.31105</td>
      <td>-0.18847</td>
      <td>0.49959</td>
      <td>0.31438</td>
      <td>0.15908</td>
      <td>0.49461</td>
      <td>0.41366</td>
      <td>-0.20732</td>
      <td>0.48545</td>
      <td>...</td>
      <td>-0.08655</td>
      <td>0.49259</td>
      <td>0.65998</td>
      <td>-0.08655</td>
      <td>0.49775</td>
      <td>0.80339</td>
      <td>-0.05516</td>
      <td>0.50594</td>
      <td>0.77790</td>
      <td>0.21570</td>
    </tr>
    <tr>
      <th>449</th>
      <td>0.50159</td>
      <td>0.30896</td>
      <td>-0.18030</td>
      <td>0.49911</td>
      <td>0.31427</td>
      <td>0.16204</td>
      <td>0.49837</td>
      <td>0.40873</td>
      <td>-0.27861</td>
      <td>0.48633</td>
      <td>...</td>
      <td>-0.08451</td>
      <td>0.49287</td>
      <td>0.65955</td>
      <td>-0.08451</td>
      <td>0.49824</td>
      <td>0.80340</td>
      <td>-0.04664</td>
      <td>0.50558</td>
      <td>0.77802</td>
      <td>0.16839</td>
    </tr>
    <tr>
      <th>450</th>
      <td>0.50127</td>
      <td>0.30782</td>
      <td>-0.18365</td>
      <td>0.49925</td>
      <td>0.31336</td>
      <td>0.16181</td>
      <td>0.49960</td>
      <td>0.40653</td>
      <td>-0.30007</td>
      <td>0.48719</td>
      <td>...</td>
      <td>-0.07810</td>
      <td>0.49464</td>
      <td>0.65987</td>
      <td>-0.07810</td>
      <td>0.49854</td>
      <td>0.80347</td>
      <td>-0.04287</td>
      <td>0.50537</td>
      <td>0.77825</td>
      <td>0.18306</td>
    </tr>
    <tr>
      <th>451</th>
      <td>0.50094</td>
      <td>0.30818</td>
      <td>-0.18425</td>
      <td>0.49903</td>
      <td>0.31375</td>
      <td>0.16364</td>
      <td>0.49851</td>
      <td>0.40773</td>
      <td>-0.25553</td>
      <td>0.49312</td>
      <td>...</td>
      <td>-0.06692</td>
      <td>0.49756</td>
      <td>0.66010</td>
      <td>-0.06692</td>
      <td>0.49904</td>
      <td>0.80362</td>
      <td>-0.01146</td>
      <td>0.50384</td>
      <td>0.77973</td>
      <td>0.20066</td>
    </tr>
    <tr>
      <th>452</th>
      <td>0.50057</td>
      <td>0.30834</td>
      <td>-0.18626</td>
      <td>0.49917</td>
      <td>0.31390</td>
      <td>0.17097</td>
      <td>0.49798</td>
      <td>0.40910</td>
      <td>-0.23715</td>
      <td>0.49445</td>
      <td>...</td>
      <td>-0.06825</td>
      <td>0.49823</td>
      <td>0.65972</td>
      <td>-0.06825</td>
      <td>0.49966</td>
      <td>0.80358</td>
      <td>-0.01588</td>
      <td>0.50352</td>
      <td>0.77990</td>
      <td>0.19366</td>
    </tr>
  </tbody>
</table>
<p>453 rows × 36 columns</p>
</div>




```python
sqaut_45_0 = pd.read_csv('datacsv\\sqaut_45_0.csv')
sqaut_45_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50278</td>
      <td>0.33061</td>
      <td>-0.20662</td>
      <td>0.48051</td>
      <td>0.33222</td>
      <td>0.09142</td>
      <td>0.43921</td>
      <td>0.37550</td>
      <td>-0.16385</td>
      <td>0.44026</td>
      <td>...</td>
      <td>-0.06092</td>
      <td>0.50238</td>
      <td>0.66334</td>
      <td>-0.06092</td>
      <td>0.51824</td>
      <td>0.79167</td>
      <td>0.03072</td>
      <td>0.48390</td>
      <td>0.74264</td>
      <td>0.30057</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50219</td>
      <td>0.33202</td>
      <td>-0.20904</td>
      <td>0.48333</td>
      <td>0.33270</td>
      <td>0.08975</td>
      <td>0.43425</td>
      <td>0.37413</td>
      <td>-0.15494</td>
      <td>0.43161</td>
      <td>...</td>
      <td>-0.05813</td>
      <td>0.50239</td>
      <td>0.66577</td>
      <td>-0.05813</td>
      <td>0.51773</td>
      <td>0.79166</td>
      <td>0.01264</td>
      <td>0.48519</td>
      <td>0.74349</td>
      <td>0.32872</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50098</td>
      <td>0.33431</td>
      <td>-0.21305</td>
      <td>0.48335</td>
      <td>0.33411</td>
      <td>0.08579</td>
      <td>0.42711</td>
      <td>0.37352</td>
      <td>-0.15521</td>
      <td>0.42918</td>
      <td>...</td>
      <td>-0.05066</td>
      <td>0.50387</td>
      <td>0.66939</td>
      <td>-0.05066</td>
      <td>0.51755</td>
      <td>0.79188</td>
      <td>0.03387</td>
      <td>0.48563</td>
      <td>0.74536</td>
      <td>0.35632</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50073</td>
      <td>0.33552</td>
      <td>-0.21434</td>
      <td>0.48329</td>
      <td>0.33575</td>
      <td>0.08439</td>
      <td>0.42667</td>
      <td>0.37265</td>
      <td>-0.15455</td>
      <td>0.42809</td>
      <td>...</td>
      <td>-0.05061</td>
      <td>0.50511</td>
      <td>0.67142</td>
      <td>-0.05061</td>
      <td>0.51720</td>
      <td>0.79282</td>
      <td>0.04081</td>
      <td>0.48584</td>
      <td>0.74688</td>
      <td>0.35179</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.49965</td>
      <td>0.33683</td>
      <td>-0.21369</td>
      <td>0.48346</td>
      <td>0.33832</td>
      <td>0.08523</td>
      <td>0.42346</td>
      <td>0.37082</td>
      <td>-0.15266</td>
      <td>0.42938</td>
      <td>...</td>
      <td>-0.06260</td>
      <td>0.50828</td>
      <td>0.67111</td>
      <td>-0.06260</td>
      <td>0.51718</td>
      <td>0.79286</td>
      <td>-0.01439</td>
      <td>0.48443</td>
      <td>0.74799</td>
      <td>0.34947</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>341</th>
      <td>0.52727</td>
      <td>0.33565</td>
      <td>-0.22666</td>
      <td>0.47197</td>
      <td>0.33113</td>
      <td>0.05954</td>
      <td>0.53022</td>
      <td>0.43929</td>
      <td>-0.24955</td>
      <td>0.46778</td>
      <td>...</td>
      <td>-0.07039</td>
      <td>0.50492</td>
      <td>0.66080</td>
      <td>-0.07039</td>
      <td>0.51919</td>
      <td>0.79129</td>
      <td>0.00150</td>
      <td>0.47872</td>
      <td>0.75257</td>
      <td>0.33794</td>
    </tr>
    <tr>
      <th>342</th>
      <td>0.52693</td>
      <td>0.33558</td>
      <td>-0.23224</td>
      <td>0.47054</td>
      <td>0.33112</td>
      <td>0.05926</td>
      <td>0.52842</td>
      <td>0.43882</td>
      <td>-0.26082</td>
      <td>0.46744</td>
      <td>...</td>
      <td>-0.08372</td>
      <td>0.50396</td>
      <td>0.66018</td>
      <td>-0.08372</td>
      <td>0.51871</td>
      <td>0.79063</td>
      <td>-0.02823</td>
      <td>0.47904</td>
      <td>0.75155</td>
      <td>0.34103</td>
    </tr>
    <tr>
      <th>343</th>
      <td>0.52670</td>
      <td>0.33546</td>
      <td>-0.22923</td>
      <td>0.46977</td>
      <td>0.33111</td>
      <td>0.06098</td>
      <td>0.52825</td>
      <td>0.43830</td>
      <td>-0.25728</td>
      <td>0.46712</td>
      <td>...</td>
      <td>-0.08106</td>
      <td>0.50353</td>
      <td>0.65965</td>
      <td>-0.08106</td>
      <td>0.51816</td>
      <td>0.78956</td>
      <td>-0.02389</td>
      <td>0.47918</td>
      <td>0.75005</td>
      <td>0.33596</td>
    </tr>
    <tr>
      <th>344</th>
      <td>0.52710</td>
      <td>0.33626</td>
      <td>-0.21929</td>
      <td>0.46976</td>
      <td>0.33167</td>
      <td>0.06296</td>
      <td>0.53005</td>
      <td>0.43782</td>
      <td>-0.24949</td>
      <td>0.46674</td>
      <td>...</td>
      <td>-0.07658</td>
      <td>0.50363</td>
      <td>0.66296</td>
      <td>-0.07658</td>
      <td>0.51888</td>
      <td>0.78960</td>
      <td>-0.01214</td>
      <td>0.48093</td>
      <td>0.75025</td>
      <td>0.28955</td>
    </tr>
    <tr>
      <th>345</th>
      <td>0.52797</td>
      <td>0.33645</td>
      <td>-0.18421</td>
      <td>0.46925</td>
      <td>0.33234</td>
      <td>0.07603</td>
      <td>0.53288</td>
      <td>0.43743</td>
      <td>-0.21857</td>
      <td>0.46560</td>
      <td>...</td>
      <td>-0.07580</td>
      <td>0.50384</td>
      <td>0.66565</td>
      <td>-0.07580</td>
      <td>0.51926</td>
      <td>0.78941</td>
      <td>0.00134</td>
      <td>0.48161</td>
      <td>0.75105</td>
      <td>0.27528</td>
    </tr>
  </tbody>
</table>
<p>346 rows × 36 columns</p>
</div>




```python
sqaut_60_0 = pd.read_csv('datacsv\\sqaut_60_0.csv')
sqaut_60_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.51656</td>
      <td>0.32791</td>
      <td>-0.08956</td>
      <td>0.44090</td>
      <td>0.33346</td>
      <td>0.00446</td>
      <td>0.46737</td>
      <td>0.38269</td>
      <td>-0.16776</td>
      <td>0.41140</td>
      <td>...</td>
      <td>-0.02841</td>
      <td>0.51193</td>
      <td>0.66531</td>
      <td>-0.02841</td>
      <td>0.52495</td>
      <td>0.78506</td>
      <td>0.11654</td>
      <td>0.43108</td>
      <td>0.76221</td>
      <td>0.31593</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.51620</td>
      <td>0.32810</td>
      <td>-0.08957</td>
      <td>0.44083</td>
      <td>0.33514</td>
      <td>0.00873</td>
      <td>0.47009</td>
      <td>0.38373</td>
      <td>-0.16303</td>
      <td>0.41127</td>
      <td>...</td>
      <td>-0.00531</td>
      <td>0.51237</td>
      <td>0.66257</td>
      <td>-0.00531</td>
      <td>0.52539</td>
      <td>0.78497</td>
      <td>0.11112</td>
      <td>0.43170</td>
      <td>0.76190</td>
      <td>0.29050</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.51483</td>
      <td>0.32927</td>
      <td>-0.09697</td>
      <td>0.44060</td>
      <td>0.34048</td>
      <td>0.01154</td>
      <td>0.46040</td>
      <td>0.38254</td>
      <td>-0.14695</td>
      <td>0.41124</td>
      <td>...</td>
      <td>-0.00716</td>
      <td>0.51337</td>
      <td>0.66232</td>
      <td>-0.00716</td>
      <td>0.52598</td>
      <td>0.78492</td>
      <td>0.11022</td>
      <td>0.43187</td>
      <td>0.76158</td>
      <td>0.29847</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.51410</td>
      <td>0.33024</td>
      <td>-0.09892</td>
      <td>0.44043</td>
      <td>0.34245</td>
      <td>0.01192</td>
      <td>0.45755</td>
      <td>0.38164</td>
      <td>-0.15039</td>
      <td>0.41091</td>
      <td>...</td>
      <td>-0.00982</td>
      <td>0.51375</td>
      <td>0.66237</td>
      <td>-0.00982</td>
      <td>0.52625</td>
      <td>0.78520</td>
      <td>0.10513</td>
      <td>0.43188</td>
      <td>0.76146</td>
      <td>0.31569</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.51332</td>
      <td>0.33404</td>
      <td>-0.08669</td>
      <td>0.44043</td>
      <td>0.34635</td>
      <td>0.01194</td>
      <td>0.45883</td>
      <td>0.38546</td>
      <td>-0.10143</td>
      <td>0.41069</td>
      <td>...</td>
      <td>-0.03260</td>
      <td>0.51514</td>
      <td>0.66238</td>
      <td>-0.03260</td>
      <td>0.52641</td>
      <td>0.78539</td>
      <td>0.07407</td>
      <td>0.43187</td>
      <td>0.76088</td>
      <td>0.30394</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>403</th>
      <td>0.52849</td>
      <td>0.33027</td>
      <td>-0.14684</td>
      <td>0.43888</td>
      <td>0.32876</td>
      <td>-0.05744</td>
      <td>0.54018</td>
      <td>0.43103</td>
      <td>-0.10809</td>
      <td>0.43842</td>
      <td>...</td>
      <td>-0.00922</td>
      <td>0.51084</td>
      <td>0.66265</td>
      <td>-0.00922</td>
      <td>0.52564</td>
      <td>0.78697</td>
      <td>0.11213</td>
      <td>0.43538</td>
      <td>0.76134</td>
      <td>0.25995</td>
    </tr>
    <tr>
      <th>404</th>
      <td>0.52853</td>
      <td>0.33030</td>
      <td>-0.15019</td>
      <td>0.43887</td>
      <td>0.32872</td>
      <td>-0.05725</td>
      <td>0.53992</td>
      <td>0.43094</td>
      <td>-0.11139</td>
      <td>0.43818</td>
      <td>...</td>
      <td>-0.00896</td>
      <td>0.51082</td>
      <td>0.66264</td>
      <td>-0.00896</td>
      <td>0.52564</td>
      <td>0.78698</td>
      <td>0.11377</td>
      <td>0.43544</td>
      <td>0.76109</td>
      <td>0.25612</td>
    </tr>
    <tr>
      <th>405</th>
      <td>0.52856</td>
      <td>0.33017</td>
      <td>-0.15326</td>
      <td>0.43887</td>
      <td>0.32833</td>
      <td>-0.05856</td>
      <td>0.53987</td>
      <td>0.43047</td>
      <td>-0.11382</td>
      <td>0.43804</td>
      <td>...</td>
      <td>-0.01893</td>
      <td>0.51076</td>
      <td>0.66229</td>
      <td>-0.01893</td>
      <td>0.52594</td>
      <td>0.78717</td>
      <td>0.09605</td>
      <td>0.43544</td>
      <td>0.75969</td>
      <td>0.26050</td>
    </tr>
    <tr>
      <th>406</th>
      <td>0.52860</td>
      <td>0.33076</td>
      <td>-0.15403</td>
      <td>0.43888</td>
      <td>0.32851</td>
      <td>-0.05893</td>
      <td>0.53986</td>
      <td>0.43096</td>
      <td>-0.11424</td>
      <td>0.43734</td>
      <td>...</td>
      <td>-0.01832</td>
      <td>0.51063</td>
      <td>0.66258</td>
      <td>-0.01832</td>
      <td>0.52585</td>
      <td>0.78838</td>
      <td>0.09716</td>
      <td>0.43533</td>
      <td>0.76016</td>
      <td>0.24683</td>
    </tr>
    <tr>
      <th>407</th>
      <td>0.52868</td>
      <td>0.33092</td>
      <td>-0.15353</td>
      <td>0.43909</td>
      <td>0.32885</td>
      <td>-0.05889</td>
      <td>0.53982</td>
      <td>0.43127</td>
      <td>-0.11335</td>
      <td>0.43638</td>
      <td>...</td>
      <td>-0.01914</td>
      <td>0.51060</td>
      <td>0.66264</td>
      <td>-0.01914</td>
      <td>0.52585</td>
      <td>0.78919</td>
      <td>0.09697</td>
      <td>0.43533</td>
      <td>0.76155</td>
      <td>0.24476</td>
    </tr>
  </tbody>
</table>
<p>408 rows × 36 columns</p>
</div>




```python
sqaut_90_0 = pd.read_csv('datacsv\\sqaut_90_0.csv')
sqaut_90_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50870</td>
      <td>0.34448</td>
      <td>-0.07621</td>
      <td>0.43327</td>
      <td>0.34367</td>
      <td>-0.05462</td>
      <td>0.50750</td>
      <td>0.37535</td>
      <td>-0.23193</td>
      <td>0.43039</td>
      <td>...</td>
      <td>-0.12058</td>
      <td>0.51457</td>
      <td>0.58579</td>
      <td>-0.12058</td>
      <td>0.52811</td>
      <td>0.67933</td>
      <td>0.08148</td>
      <td>0.43182</td>
      <td>0.68721</td>
      <td>-0.05384</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50870</td>
      <td>0.34562</td>
      <td>-0.07767</td>
      <td>0.43296</td>
      <td>0.34611</td>
      <td>-0.04761</td>
      <td>0.50713</td>
      <td>0.37781</td>
      <td>-0.23751</td>
      <td>0.43040</td>
      <td>...</td>
      <td>-0.07370</td>
      <td>0.51836</td>
      <td>0.60715</td>
      <td>-0.07370</td>
      <td>0.52925</td>
      <td>0.67926</td>
      <td>0.22453</td>
      <td>0.43184</td>
      <td>0.68729</td>
      <td>-0.09725</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50832</td>
      <td>0.35003</td>
      <td>-0.07042</td>
      <td>0.43243</td>
      <td>0.35061</td>
      <td>-0.04228</td>
      <td>0.50704</td>
      <td>0.38142</td>
      <td>-0.22647</td>
      <td>0.43067</td>
      <td>...</td>
      <td>-0.08798</td>
      <td>0.51876</td>
      <td>0.60261</td>
      <td>-0.08798</td>
      <td>0.52973</td>
      <td>0.67932</td>
      <td>0.20434</td>
      <td>0.43136</td>
      <td>0.68777</td>
      <td>-0.05301</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50791</td>
      <td>0.35764</td>
      <td>-0.07741</td>
      <td>0.43233</td>
      <td>0.35799</td>
      <td>-0.04338</td>
      <td>0.50473</td>
      <td>0.38546</td>
      <td>-0.24108</td>
      <td>0.43007</td>
      <td>...</td>
      <td>-0.09509</td>
      <td>0.51919</td>
      <td>0.60007</td>
      <td>-0.09509</td>
      <td>0.52972</td>
      <td>0.67920</td>
      <td>0.19841</td>
      <td>0.43031</td>
      <td>0.68838</td>
      <td>-0.05735</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50724</td>
      <td>0.36484</td>
      <td>-0.07962</td>
      <td>0.43251</td>
      <td>0.36380</td>
      <td>-0.05639</td>
      <td>0.50483</td>
      <td>0.39302</td>
      <td>-0.24861</td>
      <td>0.42911</td>
      <td>...</td>
      <td>-0.21456</td>
      <td>0.52000</td>
      <td>0.59489</td>
      <td>-0.21456</td>
      <td>0.52977</td>
      <td>0.67967</td>
      <td>0.02845</td>
      <td>0.42986</td>
      <td>0.68907</td>
      <td>-0.05798</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>286</th>
      <td>0.51587</td>
      <td>0.33055</td>
      <td>-0.09722</td>
      <td>0.43343</td>
      <td>0.32596</td>
      <td>-0.11766</td>
      <td>0.52271</td>
      <td>0.41487</td>
      <td>-0.05168</td>
      <td>0.42610</td>
      <td>...</td>
      <td>0.07874</td>
      <td>0.51618</td>
      <td>0.58763</td>
      <td>0.07874</td>
      <td>0.53171</td>
      <td>0.68220</td>
      <td>0.25769</td>
      <td>0.42817</td>
      <td>0.68795</td>
      <td>0.15743</td>
    </tr>
    <tr>
      <th>287</th>
      <td>0.51609</td>
      <td>0.33067</td>
      <td>-0.09920</td>
      <td>0.43355</td>
      <td>0.32592</td>
      <td>-0.11746</td>
      <td>0.52276</td>
      <td>0.41510</td>
      <td>-0.05302</td>
      <td>0.42611</td>
      <td>...</td>
      <td>0.07863</td>
      <td>0.51624</td>
      <td>0.58764</td>
      <td>0.07863</td>
      <td>0.53183</td>
      <td>0.68243</td>
      <td>0.25823</td>
      <td>0.42817</td>
      <td>0.68799</td>
      <td>0.16120</td>
    </tr>
    <tr>
      <th>288</th>
      <td>0.51634</td>
      <td>0.33029</td>
      <td>-0.10506</td>
      <td>0.43363</td>
      <td>0.32537</td>
      <td>-0.11768</td>
      <td>0.52276</td>
      <td>0.41455</td>
      <td>-0.05375</td>
      <td>0.42611</td>
      <td>...</td>
      <td>0.06982</td>
      <td>0.51625</td>
      <td>0.58585</td>
      <td>0.06982</td>
      <td>0.53190</td>
      <td>0.68204</td>
      <td>0.24572</td>
      <td>0.42888</td>
      <td>0.68799</td>
      <td>0.17189</td>
    </tr>
    <tr>
      <th>289</th>
      <td>0.51638</td>
      <td>0.32747</td>
      <td>-0.10542</td>
      <td>0.43369</td>
      <td>0.32263</td>
      <td>-0.11742</td>
      <td>0.52265</td>
      <td>0.41092</td>
      <td>-0.05266</td>
      <td>0.42617</td>
      <td>...</td>
      <td>0.06007</td>
      <td>0.51622</td>
      <td>0.57958</td>
      <td>0.06007</td>
      <td>0.53227</td>
      <td>0.67855</td>
      <td>0.22501</td>
      <td>0.42939</td>
      <td>0.68645</td>
      <td>0.16680</td>
    </tr>
    <tr>
      <th>290</th>
      <td>0.51652</td>
      <td>0.32759</td>
      <td>-0.11348</td>
      <td>0.43369</td>
      <td>0.32274</td>
      <td>-0.12039</td>
      <td>0.52264</td>
      <td>0.41096</td>
      <td>-0.06169</td>
      <td>0.42615</td>
      <td>...</td>
      <td>0.06318</td>
      <td>0.51615</td>
      <td>0.58039</td>
      <td>0.06318</td>
      <td>0.53239</td>
      <td>0.67864</td>
      <td>0.23512</td>
      <td>0.42938</td>
      <td>0.68647</td>
      <td>0.16675</td>
    </tr>
  </tbody>
</table>
<p>291 rows × 36 columns</p>
</div>




```python
sqaut_105_0 = pd.read_csv('datacsv\\sqaut_105_0.csv')
sqaut_105_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.55921</td>
      <td>0.33499</td>
      <td>0.03540</td>
      <td>0.48923</td>
      <td>0.33347</td>
      <td>-0.11283</td>
      <td>0.58833</td>
      <td>0.37356</td>
      <td>-0.13551</td>
      <td>0.52670</td>
      <td>...</td>
      <td>0.10351</td>
      <td>0.55898</td>
      <td>0.64846</td>
      <td>0.10351</td>
      <td>0.56725</td>
      <td>0.75780</td>
      <td>0.26700</td>
      <td>0.47119</td>
      <td>0.78939</td>
      <td>0.09310</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.55931</td>
      <td>0.33556</td>
      <td>0.02340</td>
      <td>0.48854</td>
      <td>0.33392</td>
      <td>-0.10879</td>
      <td>0.58782</td>
      <td>0.37724</td>
      <td>-0.13549</td>
      <td>0.51881</td>
      <td>...</td>
      <td>0.08979</td>
      <td>0.55897</td>
      <td>0.64866</td>
      <td>0.08979</td>
      <td>0.56745</td>
      <td>0.75940</td>
      <td>0.25712</td>
      <td>0.47173</td>
      <td>0.78644</td>
      <td>0.14126</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.55907</td>
      <td>0.33945</td>
      <td>0.02492</td>
      <td>0.48851</td>
      <td>0.33600</td>
      <td>-0.10984</td>
      <td>0.58846</td>
      <td>0.38225</td>
      <td>-0.12741</td>
      <td>0.51980</td>
      <td>...</td>
      <td>0.07919</td>
      <td>0.55884</td>
      <td>0.64867</td>
      <td>0.07919</td>
      <td>0.56752</td>
      <td>0.76028</td>
      <td>0.24409</td>
      <td>0.47192</td>
      <td>0.78543</td>
      <td>0.13741</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.55846</td>
      <td>0.34109</td>
      <td>0.02500</td>
      <td>0.48853</td>
      <td>0.33685</td>
      <td>-0.11233</td>
      <td>0.58860</td>
      <td>0.38384</td>
      <td>-0.12834</td>
      <td>0.52040</td>
      <td>...</td>
      <td>0.07611</td>
      <td>0.55872</td>
      <td>0.64862</td>
      <td>0.07611</td>
      <td>0.56753</td>
      <td>0.76024</td>
      <td>0.24839</td>
      <td>0.47210</td>
      <td>0.78455</td>
      <td>0.14009</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.55694</td>
      <td>0.34465</td>
      <td>0.02800</td>
      <td>0.48898</td>
      <td>0.34030</td>
      <td>-0.10988</td>
      <td>0.58946</td>
      <td>0.38773</td>
      <td>-0.12597</td>
      <td>0.52327</td>
      <td>...</td>
      <td>0.06744</td>
      <td>0.55851</td>
      <td>0.64869</td>
      <td>0.06744</td>
      <td>0.56752</td>
      <td>0.76021</td>
      <td>0.22878</td>
      <td>0.47210</td>
      <td>0.78268</td>
      <td>0.13102</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>403</th>
      <td>0.56106</td>
      <td>0.33240</td>
      <td>0.00670</td>
      <td>0.47659</td>
      <td>0.32894</td>
      <td>-0.12215</td>
      <td>0.55583</td>
      <td>0.42732</td>
      <td>0.06791</td>
      <td>0.46425</td>
      <td>...</td>
      <td>0.13309</td>
      <td>0.55608</td>
      <td>0.64841</td>
      <td>0.13309</td>
      <td>0.56421</td>
      <td>0.76165</td>
      <td>0.29943</td>
      <td>0.47673</td>
      <td>0.78706</td>
      <td>0.09831</td>
    </tr>
    <tr>
      <th>404</th>
      <td>0.56100</td>
      <td>0.33238</td>
      <td>0.00499</td>
      <td>0.47653</td>
      <td>0.32895</td>
      <td>-0.12122</td>
      <td>0.55715</td>
      <td>0.42725</td>
      <td>0.06689</td>
      <td>0.46439</td>
      <td>...</td>
      <td>0.13145</td>
      <td>0.55609</td>
      <td>0.64828</td>
      <td>0.13145</td>
      <td>0.56423</td>
      <td>0.76171</td>
      <td>0.29672</td>
      <td>0.47675</td>
      <td>0.78736</td>
      <td>0.09337</td>
    </tr>
    <tr>
      <th>405</th>
      <td>0.56105</td>
      <td>0.33078</td>
      <td>0.00179</td>
      <td>0.47640</td>
      <td>0.32881</td>
      <td>-0.12113</td>
      <td>0.55966</td>
      <td>0.42503</td>
      <td>0.06675</td>
      <td>0.46449</td>
      <td>...</td>
      <td>0.13278</td>
      <td>0.55711</td>
      <td>0.64769</td>
      <td>0.13278</td>
      <td>0.56439</td>
      <td>0.75976</td>
      <td>0.32003</td>
      <td>0.47693</td>
      <td>0.78707</td>
      <td>0.09703</td>
    </tr>
    <tr>
      <th>406</th>
      <td>0.56105</td>
      <td>0.33080</td>
      <td>0.00187</td>
      <td>0.47637</td>
      <td>0.32923</td>
      <td>-0.11729</td>
      <td>0.56166</td>
      <td>0.42480</td>
      <td>0.06739</td>
      <td>0.46453</td>
      <td>...</td>
      <td>0.13082</td>
      <td>0.55716</td>
      <td>0.64747</td>
      <td>0.13082</td>
      <td>0.56435</td>
      <td>0.76000</td>
      <td>0.30642</td>
      <td>0.47694</td>
      <td>0.78708</td>
      <td>0.06684</td>
    </tr>
    <tr>
      <th>407</th>
      <td>0.56105</td>
      <td>0.33126</td>
      <td>-0.00031</td>
      <td>0.47616</td>
      <td>0.32980</td>
      <td>-0.11417</td>
      <td>0.56408</td>
      <td>0.42488</td>
      <td>0.06680</td>
      <td>0.46452</td>
      <td>...</td>
      <td>0.12815</td>
      <td>0.55716</td>
      <td>0.64747</td>
      <td>0.12815</td>
      <td>0.56419</td>
      <td>0.76028</td>
      <td>0.29882</td>
      <td>0.47694</td>
      <td>0.78706</td>
      <td>0.06682</td>
    </tr>
  </tbody>
</table>
<p>408 rows × 36 columns</p>
</div>




```python
sqaut_135_0 = pd.read_csv('datacsv\\sqaut_135_0.csv')
sqaut_135_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.51182</td>
      <td>0.33188</td>
      <td>0.12366</td>
      <td>0.50993</td>
      <td>0.33574</td>
      <td>-0.20148</td>
      <td>0.55025</td>
      <td>0.35915</td>
      <td>0.19552</td>
      <td>0.57292</td>
      <td>...</td>
      <td>0.18115</td>
      <td>0.51591</td>
      <td>0.64435</td>
      <td>0.18115</td>
      <td>0.50556</td>
      <td>0.74830</td>
      <td>0.28076</td>
      <td>0.48021</td>
      <td>0.79546</td>
      <td>0.03613</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.51555</td>
      <td>0.33126</td>
      <td>0.12438</td>
      <td>0.50513</td>
      <td>0.33435</td>
      <td>-0.19117</td>
      <td>0.55758</td>
      <td>0.37283</td>
      <td>0.05723</td>
      <td>0.57076</td>
      <td>...</td>
      <td>0.19331</td>
      <td>0.52342</td>
      <td>0.64453</td>
      <td>0.19331</td>
      <td>0.51498</td>
      <td>0.74816</td>
      <td>0.30360</td>
      <td>0.47990</td>
      <td>0.79521</td>
      <td>0.03620</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.52068</td>
      <td>0.33613</td>
      <td>0.12152</td>
      <td>0.50308</td>
      <td>0.33488</td>
      <td>-0.19280</td>
      <td>0.56276</td>
      <td>0.37294</td>
      <td>0.08778</td>
      <td>0.57055</td>
      <td>...</td>
      <td>0.19629</td>
      <td>0.52804</td>
      <td>0.64522</td>
      <td>0.19629</td>
      <td>0.51902</td>
      <td>0.74821</td>
      <td>0.31119</td>
      <td>0.47979</td>
      <td>0.79526</td>
      <td>0.04664</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.52359</td>
      <td>0.33808</td>
      <td>0.12103</td>
      <td>0.50176</td>
      <td>0.33488</td>
      <td>-0.19148</td>
      <td>0.56429</td>
      <td>0.37498</td>
      <td>0.05911</td>
      <td>0.56697</td>
      <td>...</td>
      <td>0.19371</td>
      <td>0.52939</td>
      <td>0.64527</td>
      <td>0.19371</td>
      <td>0.52015</td>
      <td>0.74821</td>
      <td>0.30375</td>
      <td>0.47942</td>
      <td>0.79526</td>
      <td>0.03954</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52281</td>
      <td>0.34148</td>
      <td>0.11495</td>
      <td>0.50233</td>
      <td>0.33813</td>
      <td>-0.20721</td>
      <td>0.56410</td>
      <td>0.37503</td>
      <td>0.13745</td>
      <td>0.56664</td>
      <td>...</td>
      <td>0.20555</td>
      <td>0.53104</td>
      <td>0.64704</td>
      <td>0.20555</td>
      <td>0.52108</td>
      <td>0.74909</td>
      <td>0.32850</td>
      <td>0.47867</td>
      <td>0.79590</td>
      <td>0.06267</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>341</th>
      <td>0.53183</td>
      <td>0.33095</td>
      <td>0.05278</td>
      <td>0.47709</td>
      <td>0.32835</td>
      <td>-0.24579</td>
      <td>0.53701</td>
      <td>0.42575</td>
      <td>0.10613</td>
      <td>0.47041</td>
      <td>...</td>
      <td>0.19705</td>
      <td>0.52581</td>
      <td>0.65113</td>
      <td>0.19705</td>
      <td>0.51490</td>
      <td>0.75481</td>
      <td>0.33651</td>
      <td>0.48022</td>
      <td>0.79882</td>
      <td>0.10649</td>
    </tr>
    <tr>
      <th>342</th>
      <td>0.53413</td>
      <td>0.33006</td>
      <td>0.04472</td>
      <td>0.47716</td>
      <td>0.32813</td>
      <td>-0.24196</td>
      <td>0.53748</td>
      <td>0.42575</td>
      <td>0.10262</td>
      <td>0.47312</td>
      <td>...</td>
      <td>0.18158</td>
      <td>0.52982</td>
      <td>0.65068</td>
      <td>0.18158</td>
      <td>0.51813</td>
      <td>0.75299</td>
      <td>0.31370</td>
      <td>0.48039</td>
      <td>0.79627</td>
      <td>0.09286</td>
    </tr>
    <tr>
      <th>343</th>
      <td>0.53507</td>
      <td>0.32909</td>
      <td>0.04698</td>
      <td>0.47720</td>
      <td>0.32796</td>
      <td>-0.23756</td>
      <td>0.53781</td>
      <td>0.42536</td>
      <td>0.10209</td>
      <td>0.47372</td>
      <td>...</td>
      <td>0.16527</td>
      <td>0.52994</td>
      <td>0.65055</td>
      <td>0.16527</td>
      <td>0.51812</td>
      <td>0.75262</td>
      <td>0.28794</td>
      <td>0.48103</td>
      <td>0.79466</td>
      <td>0.08855</td>
    </tr>
    <tr>
      <th>344</th>
      <td>0.53491</td>
      <td>0.32906</td>
      <td>0.05799</td>
      <td>0.47627</td>
      <td>0.32866</td>
      <td>-0.22934</td>
      <td>0.53804</td>
      <td>0.42550</td>
      <td>0.11175</td>
      <td>0.47298</td>
      <td>...</td>
      <td>0.16761</td>
      <td>0.53035</td>
      <td>0.65078</td>
      <td>0.16761</td>
      <td>0.51797</td>
      <td>0.75366</td>
      <td>0.28850</td>
      <td>0.48105</td>
      <td>0.79476</td>
      <td>0.08053</td>
    </tr>
    <tr>
      <th>345</th>
      <td>0.53486</td>
      <td>0.32907</td>
      <td>0.05924</td>
      <td>0.47636</td>
      <td>0.32891</td>
      <td>-0.22600</td>
      <td>0.53782</td>
      <td>0.42585</td>
      <td>0.10805</td>
      <td>0.47198</td>
      <td>...</td>
      <td>0.17116</td>
      <td>0.52972</td>
      <td>0.65152</td>
      <td>0.17116</td>
      <td>0.51816</td>
      <td>0.75360</td>
      <td>0.29683</td>
      <td>0.48125</td>
      <td>0.79420</td>
      <td>0.08550</td>
    </tr>
  </tbody>
</table>
<p>346 rows × 36 columns</p>
</div>




```python
sqaut_155_0 = pd.read_csv('datacsv\\sqaut_155_0.csv')
sqaut_155_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.52307</td>
      <td>0.35333</td>
      <td>0.12872</td>
      <td>0.51865</td>
      <td>0.34491</td>
      <td>-0.20355</td>
      <td>0.56487</td>
      <td>0.38451</td>
      <td>0.20305</td>
      <td>0.56480</td>
      <td>...</td>
      <td>0.16330</td>
      <td>0.50255</td>
      <td>0.66388</td>
      <td>0.16330</td>
      <td>0.49990</td>
      <td>0.78697</td>
      <td>0.24744</td>
      <td>0.50283</td>
      <td>0.80373</td>
      <td>0.08192</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.52299</td>
      <td>0.35637</td>
      <td>0.13162</td>
      <td>0.51868</td>
      <td>0.34943</td>
      <td>-0.20366</td>
      <td>0.56632</td>
      <td>0.39128</td>
      <td>0.21857</td>
      <td>0.56720</td>
      <td>...</td>
      <td>0.16694</td>
      <td>0.50281</td>
      <td>0.66481</td>
      <td>0.16694</td>
      <td>0.50119</td>
      <td>0.78777</td>
      <td>0.25638</td>
      <td>0.50302</td>
      <td>0.80414</td>
      <td>0.09783</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.52514</td>
      <td>0.36185</td>
      <td>0.13083</td>
      <td>0.51912</td>
      <td>0.35555</td>
      <td>-0.20645</td>
      <td>0.56906</td>
      <td>0.39416</td>
      <td>0.22879</td>
      <td>0.56819</td>
      <td>...</td>
      <td>0.18167</td>
      <td>0.50316</td>
      <td>0.66593</td>
      <td>0.18167</td>
      <td>0.50250</td>
      <td>0.78732</td>
      <td>0.28666</td>
      <td>0.50310</td>
      <td>0.80390</td>
      <td>0.12828</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.52651</td>
      <td>0.36254</td>
      <td>0.12747</td>
      <td>0.51945</td>
      <td>0.35766</td>
      <td>-0.20999</td>
      <td>0.56916</td>
      <td>0.39400</td>
      <td>0.22376</td>
      <td>0.56865</td>
      <td>...</td>
      <td>0.17861</td>
      <td>0.50308</td>
      <td>0.66698</td>
      <td>0.17861</td>
      <td>0.50314</td>
      <td>0.78746</td>
      <td>0.27629</td>
      <td>0.50373</td>
      <td>0.80440</td>
      <td>0.12054</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52680</td>
      <td>0.36515</td>
      <td>0.13295</td>
      <td>0.52066</td>
      <td>0.36278</td>
      <td>-0.21370</td>
      <td>0.56898</td>
      <td>0.40411</td>
      <td>0.24185</td>
      <td>0.57459</td>
      <td>...</td>
      <td>0.19551</td>
      <td>0.50307</td>
      <td>0.67187</td>
      <td>0.19551</td>
      <td>0.50312</td>
      <td>0.78907</td>
      <td>0.30577</td>
      <td>0.50332</td>
      <td>0.80545</td>
      <td>0.14653</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>448</th>
      <td>0.50900</td>
      <td>0.32024</td>
      <td>0.18468</td>
      <td>0.49999</td>
      <td>0.31405</td>
      <td>-0.17761</td>
      <td>0.51914</td>
      <td>0.37213</td>
      <td>0.24370</td>
      <td>0.50234</td>
      <td>...</td>
      <td>0.13877</td>
      <td>0.49930</td>
      <td>0.65412</td>
      <td>0.13877</td>
      <td>0.49911</td>
      <td>0.78057</td>
      <td>0.18143</td>
      <td>0.50441</td>
      <td>0.80309</td>
      <td>-0.03575</td>
    </tr>
    <tr>
      <th>449</th>
      <td>0.50918</td>
      <td>0.31991</td>
      <td>0.17919</td>
      <td>0.49955</td>
      <td>0.31145</td>
      <td>-0.18284</td>
      <td>0.51594</td>
      <td>0.37534</td>
      <td>0.23681</td>
      <td>0.49696</td>
      <td>...</td>
      <td>0.15408</td>
      <td>0.49935</td>
      <td>0.65375</td>
      <td>0.15408</td>
      <td>0.49885</td>
      <td>0.77854</td>
      <td>0.21054</td>
      <td>0.50384</td>
      <td>0.80232</td>
      <td>-0.00815</td>
    </tr>
    <tr>
      <th>450</th>
      <td>0.50610</td>
      <td>0.32027</td>
      <td>0.17764</td>
      <td>0.49976</td>
      <td>0.31005</td>
      <td>-0.18287</td>
      <td>0.51047</td>
      <td>0.37938</td>
      <td>0.26176</td>
      <td>0.49826</td>
      <td>...</td>
      <td>0.16248</td>
      <td>0.49926</td>
      <td>0.65349</td>
      <td>0.16248</td>
      <td>0.49871</td>
      <td>0.77804</td>
      <td>0.23329</td>
      <td>0.50389</td>
      <td>0.80246</td>
      <td>0.01620</td>
    </tr>
    <tr>
      <th>451</th>
      <td>0.50504</td>
      <td>0.32047</td>
      <td>0.17203</td>
      <td>0.49984</td>
      <td>0.31044</td>
      <td>-0.19751</td>
      <td>0.50981</td>
      <td>0.38028</td>
      <td>0.27626</td>
      <td>0.49842</td>
      <td>...</td>
      <td>0.18368</td>
      <td>0.49948</td>
      <td>0.65453</td>
      <td>0.18368</td>
      <td>0.49858</td>
      <td>0.77808</td>
      <td>0.28422</td>
      <td>0.50386</td>
      <td>0.80248</td>
      <td>0.06426</td>
    </tr>
    <tr>
      <th>452</th>
      <td>0.50326</td>
      <td>0.32061</td>
      <td>0.17283</td>
      <td>0.49919</td>
      <td>0.31086</td>
      <td>-0.20513</td>
      <td>0.50885</td>
      <td>0.38111</td>
      <td>0.26186</td>
      <td>0.49849</td>
      <td>...</td>
      <td>0.18240</td>
      <td>0.50074</td>
      <td>0.65455</td>
      <td>0.18240</td>
      <td>0.50062</td>
      <td>0.77923</td>
      <td>0.28140</td>
      <td>0.50396</td>
      <td>0.80251</td>
      <td>0.04752</td>
    </tr>
  </tbody>
</table>
<p>453 rows × 36 columns</p>
</div>




```python
sqaut_180_0 = pd.read_csv('datacsv\\sqaut_180_0.csv')
sqaut_180_0
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.55786</td>
      <td>0.36234</td>
      <td>0.09553</td>
      <td>0.55792</td>
      <td>0.36437</td>
      <td>-0.19202</td>
      <td>0.59028</td>
      <td>0.35872</td>
      <td>0.17458</td>
      <td>0.61627</td>
      <td>...</td>
      <td>0.20454</td>
      <td>0.53919</td>
      <td>0.59963</td>
      <td>0.20454</td>
      <td>0.53697</td>
      <td>0.67845</td>
      <td>0.31929</td>
      <td>0.53200</td>
      <td>0.71144</td>
      <td>0.06626</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.55783</td>
      <td>0.36363</td>
      <td>0.08848</td>
      <td>0.55806</td>
      <td>0.36981</td>
      <td>-0.19085</td>
      <td>0.59025</td>
      <td>0.35556</td>
      <td>0.17310</td>
      <td>0.61635</td>
      <td>...</td>
      <td>0.19582</td>
      <td>0.53778</td>
      <td>0.60163</td>
      <td>0.19582</td>
      <td>0.53389</td>
      <td>0.68047</td>
      <td>0.30883</td>
      <td>0.53193</td>
      <td>0.71235</td>
      <td>0.14368</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.55794</td>
      <td>0.37057</td>
      <td>0.08980</td>
      <td>0.55909</td>
      <td>0.37965</td>
      <td>-0.18118</td>
      <td>0.59343</td>
      <td>0.36167</td>
      <td>0.17424</td>
      <td>0.61948</td>
      <td>...</td>
      <td>0.18865</td>
      <td>0.53692</td>
      <td>0.60315</td>
      <td>0.18865</td>
      <td>0.53174</td>
      <td>0.68346</td>
      <td>0.29389</td>
      <td>0.53161</td>
      <td>0.71235</td>
      <td>0.12999</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.55845</td>
      <td>0.37162</td>
      <td>0.09834</td>
      <td>0.55930</td>
      <td>0.38079</td>
      <td>-0.17379</td>
      <td>0.59322</td>
      <td>0.37045</td>
      <td>0.17476</td>
      <td>0.61955</td>
      <td>...</td>
      <td>0.18279</td>
      <td>0.53714</td>
      <td>0.60273</td>
      <td>0.18279</td>
      <td>0.53106</td>
      <td>0.68381</td>
      <td>0.27925</td>
      <td>0.53121</td>
      <td>0.71222</td>
      <td>0.06010</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.55822</td>
      <td>0.37776</td>
      <td>0.10838</td>
      <td>0.55961</td>
      <td>0.38692</td>
      <td>-0.17393</td>
      <td>0.59195</td>
      <td>0.37683</td>
      <td>0.18847</td>
      <td>0.61978</td>
      <td>...</td>
      <td>0.18453</td>
      <td>0.53777</td>
      <td>0.60112</td>
      <td>0.18453</td>
      <td>0.52982</td>
      <td>0.68530</td>
      <td>0.27936</td>
      <td>0.53119</td>
      <td>0.71140</td>
      <td>0.06425</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>401</th>
      <td>0.54583</td>
      <td>0.31966</td>
      <td>0.08410</td>
      <td>0.55221</td>
      <td>0.32889</td>
      <td>-0.20198</td>
      <td>0.52838</td>
      <td>0.40687</td>
      <td>0.08614</td>
      <td>0.53416</td>
      <td>...</td>
      <td>0.15211</td>
      <td>0.54576</td>
      <td>0.58889</td>
      <td>0.15211</td>
      <td>0.54003</td>
      <td>0.69190</td>
      <td>0.24943</td>
      <td>0.52939</td>
      <td>0.70549</td>
      <td>0.07591</td>
    </tr>
    <tr>
      <th>402</th>
      <td>0.54538</td>
      <td>0.31867</td>
      <td>0.08381</td>
      <td>0.55226</td>
      <td>0.32879</td>
      <td>-0.20608</td>
      <td>0.52823</td>
      <td>0.40678</td>
      <td>0.08674</td>
      <td>0.53424</td>
      <td>...</td>
      <td>0.15889</td>
      <td>0.54532</td>
      <td>0.58888</td>
      <td>0.15889</td>
      <td>0.53936</td>
      <td>0.69157</td>
      <td>0.26252</td>
      <td>0.52952</td>
      <td>0.70518</td>
      <td>0.08344</td>
    </tr>
    <tr>
      <th>403</th>
      <td>0.54519</td>
      <td>0.31802</td>
      <td>0.08354</td>
      <td>0.55226</td>
      <td>0.32863</td>
      <td>-0.20759</td>
      <td>0.52837</td>
      <td>0.40676</td>
      <td>0.08702</td>
      <td>0.53429</td>
      <td>...</td>
      <td>0.15937</td>
      <td>0.54508</td>
      <td>0.58871</td>
      <td>0.15937</td>
      <td>0.53909</td>
      <td>0.69141</td>
      <td>0.26283</td>
      <td>0.52962</td>
      <td>0.70492</td>
      <td>0.08316</td>
    </tr>
    <tr>
      <th>404</th>
      <td>0.54524</td>
      <td>0.31932</td>
      <td>0.08401</td>
      <td>0.55234</td>
      <td>0.32943</td>
      <td>-0.20699</td>
      <td>0.53101</td>
      <td>0.40666</td>
      <td>0.08739</td>
      <td>0.53433</td>
      <td>...</td>
      <td>0.15924</td>
      <td>0.54506</td>
      <td>0.58879</td>
      <td>0.15924</td>
      <td>0.53917</td>
      <td>0.69141</td>
      <td>0.26186</td>
      <td>0.52981</td>
      <td>0.70516</td>
      <td>0.08255</td>
    </tr>
    <tr>
      <th>405</th>
      <td>0.54557</td>
      <td>0.31958</td>
      <td>0.08364</td>
      <td>0.55267</td>
      <td>0.32951</td>
      <td>-0.20715</td>
      <td>0.53348</td>
      <td>0.40653</td>
      <td>0.08676</td>
      <td>0.53536</td>
      <td>...</td>
      <td>0.15890</td>
      <td>0.54511</td>
      <td>0.58879</td>
      <td>0.15890</td>
      <td>0.53921</td>
      <td>0.69138</td>
      <td>0.25988</td>
      <td>0.52995</td>
      <td>0.70523</td>
      <td>0.08211</td>
    </tr>
  </tbody>
</table>
<p>406 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand0_1 = pd.read_csv('datacsv\\sqaut_bad_hand0_1.csv')
sqaut_bad_hand0_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53600</td>
      <td>0.38191</td>
      <td>-0.20642</td>
      <td>0.53708</td>
      <td>0.38651</td>
      <td>0.10502</td>
      <td>0.47956</td>
      <td>0.41379</td>
      <td>-0.27309</td>
      <td>0.49222</td>
      <td>...</td>
      <td>0.02670</td>
      <td>0.51583</td>
      <td>0.67875</td>
      <td>0.02670</td>
      <td>0.54182</td>
      <td>0.78351</td>
      <td>0.15265</td>
      <td>0.55225</td>
      <td>0.74393</td>
      <td>0.36757</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53615</td>
      <td>0.38201</td>
      <td>-0.20622</td>
      <td>0.53695</td>
      <td>0.38633</td>
      <td>0.10837</td>
      <td>0.47922</td>
      <td>0.41329</td>
      <td>-0.27253</td>
      <td>0.49315</td>
      <td>...</td>
      <td>0.01024</td>
      <td>0.51647</td>
      <td>0.67850</td>
      <td>0.01024</td>
      <td>0.54194</td>
      <td>0.78403</td>
      <td>0.13418</td>
      <td>0.55318</td>
      <td>0.75452</td>
      <td>0.34542</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53616</td>
      <td>0.38389</td>
      <td>-0.20506</td>
      <td>0.53645</td>
      <td>0.38738</td>
      <td>0.11261</td>
      <td>0.47653</td>
      <td>0.41048</td>
      <td>-0.27125</td>
      <td>0.49318</td>
      <td>...</td>
      <td>0.00097</td>
      <td>0.51639</td>
      <td>0.68029</td>
      <td>0.00097</td>
      <td>0.54205</td>
      <td>0.78410</td>
      <td>0.13841</td>
      <td>0.55378</td>
      <td>0.75512</td>
      <td>0.35099</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53616</td>
      <td>0.38475</td>
      <td>-0.20479</td>
      <td>0.53619</td>
      <td>0.38799</td>
      <td>0.11326</td>
      <td>0.47506</td>
      <td>0.40946</td>
      <td>-0.27130</td>
      <td>0.49319</td>
      <td>...</td>
      <td>-0.00245</td>
      <td>0.51633</td>
      <td>0.68074</td>
      <td>-0.00245</td>
      <td>0.54207</td>
      <td>0.78420</td>
      <td>0.13575</td>
      <td>0.55405</td>
      <td>0.75472</td>
      <td>0.35052</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.53634</td>
      <td>0.38569</td>
      <td>-0.20499</td>
      <td>0.53518</td>
      <td>0.39048</td>
      <td>0.11329</td>
      <td>0.47526</td>
      <td>0.40797</td>
      <td>-0.29233</td>
      <td>0.48978</td>
      <td>...</td>
      <td>-0.02316</td>
      <td>0.51481</td>
      <td>0.68102</td>
      <td>-0.02316</td>
      <td>0.54207</td>
      <td>0.78421</td>
      <td>0.11460</td>
      <td>0.55379</td>
      <td>0.74623</td>
      <td>0.34017</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>292</th>
      <td>0.54020</td>
      <td>0.36313</td>
      <td>-0.22195</td>
      <td>0.53304</td>
      <td>0.36842</td>
      <td>0.06970</td>
      <td>0.53567</td>
      <td>0.46194</td>
      <td>-0.24193</td>
      <td>0.53488</td>
      <td>...</td>
      <td>-0.02613</td>
      <td>0.53454</td>
      <td>0.66659</td>
      <td>-0.02613</td>
      <td>0.54324</td>
      <td>0.78341</td>
      <td>0.05904</td>
      <td>0.54692</td>
      <td>0.75971</td>
      <td>0.22868</td>
    </tr>
    <tr>
      <th>293</th>
      <td>0.54030</td>
      <td>0.36242</td>
      <td>-0.22237</td>
      <td>0.53302</td>
      <td>0.36802</td>
      <td>0.06963</td>
      <td>0.53537</td>
      <td>0.46113</td>
      <td>-0.24184</td>
      <td>0.53474</td>
      <td>...</td>
      <td>-0.02631</td>
      <td>0.53437</td>
      <td>0.66596</td>
      <td>-0.02631</td>
      <td>0.54316</td>
      <td>0.78340</td>
      <td>0.06027</td>
      <td>0.54669</td>
      <td>0.75994</td>
      <td>0.23076</td>
    </tr>
    <tr>
      <th>294</th>
      <td>0.54029</td>
      <td>0.36244</td>
      <td>-0.21659</td>
      <td>0.53217</td>
      <td>0.36857</td>
      <td>0.07794</td>
      <td>0.53404</td>
      <td>0.45959</td>
      <td>-0.23693</td>
      <td>0.53154</td>
      <td>...</td>
      <td>-0.03110</td>
      <td>0.53409</td>
      <td>0.66574</td>
      <td>-0.03110</td>
      <td>0.54269</td>
      <td>0.78342</td>
      <td>0.05037</td>
      <td>0.54676</td>
      <td>0.76069</td>
      <td>0.22915</td>
    </tr>
    <tr>
      <th>295</th>
      <td>0.54027</td>
      <td>0.36242</td>
      <td>-0.22066</td>
      <td>0.53191</td>
      <td>0.36884</td>
      <td>0.07574</td>
      <td>0.53369</td>
      <td>0.45969</td>
      <td>-0.23962</td>
      <td>0.53153</td>
      <td>...</td>
      <td>-0.02983</td>
      <td>0.53407</td>
      <td>0.66664</td>
      <td>-0.02983</td>
      <td>0.54267</td>
      <td>0.78372</td>
      <td>0.05513</td>
      <td>0.54681</td>
      <td>0.76167</td>
      <td>0.23432</td>
    </tr>
    <tr>
      <th>296</th>
      <td>0.54011</td>
      <td>0.36223</td>
      <td>-0.22206</td>
      <td>0.53161</td>
      <td>0.36875</td>
      <td>0.07489</td>
      <td>0.53351</td>
      <td>0.45975</td>
      <td>-0.24458</td>
      <td>0.53179</td>
      <td>...</td>
      <td>-0.02881</td>
      <td>0.53401</td>
      <td>0.66689</td>
      <td>-0.02881</td>
      <td>0.54264</td>
      <td>0.78385</td>
      <td>0.05606</td>
      <td>0.54689</td>
      <td>0.76180</td>
      <td>0.23661</td>
    </tr>
  </tbody>
</table>
<p>297 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand25_1 = pd.read_csv('datacsv\\sqaut_bad_hand25_1.csv')
sqaut_bad_hand25_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50283</td>
      <td>0.32654</td>
      <td>-0.25566</td>
      <td>0.47083</td>
      <td>0.31880</td>
      <td>0.03910</td>
      <td>0.46061</td>
      <td>0.38460</td>
      <td>-0.30422</td>
      <td>0.42941</td>
      <td>...</td>
      <td>-0.09671</td>
      <td>0.50757</td>
      <td>0.58754</td>
      <td>-0.09671</td>
      <td>0.52020</td>
      <td>0.68103</td>
      <td>0.01921</td>
      <td>0.48058</td>
      <td>0.64389</td>
      <td>0.37523</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50153</td>
      <td>0.32731</td>
      <td>-0.26292</td>
      <td>0.47119</td>
      <td>0.31929</td>
      <td>0.03864</td>
      <td>0.45818</td>
      <td>0.38417</td>
      <td>-0.32871</td>
      <td>0.42894</td>
      <td>...</td>
      <td>-0.07300</td>
      <td>0.51003</td>
      <td>0.58982</td>
      <td>-0.07300</td>
      <td>0.52028</td>
      <td>0.68293</td>
      <td>0.05295</td>
      <td>0.48344</td>
      <td>0.64617</td>
      <td>0.37923</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.49977</td>
      <td>0.32868</td>
      <td>-0.26204</td>
      <td>0.47188</td>
      <td>0.32036</td>
      <td>0.03864</td>
      <td>0.45344</td>
      <td>0.38018</td>
      <td>-0.33923</td>
      <td>0.42894</td>
      <td>...</td>
      <td>-0.06716</td>
      <td>0.51114</td>
      <td>0.59002</td>
      <td>-0.06716</td>
      <td>0.52037</td>
      <td>0.68359</td>
      <td>0.05615</td>
      <td>0.48514</td>
      <td>0.64860</td>
      <td>0.34604</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.49859</td>
      <td>0.32985</td>
      <td>-0.26182</td>
      <td>0.47209</td>
      <td>0.32141</td>
      <td>0.04264</td>
      <td>0.45157</td>
      <td>0.37910</td>
      <td>-0.33771</td>
      <td>0.42871</td>
      <td>...</td>
      <td>-0.06425</td>
      <td>0.51182</td>
      <td>0.59010</td>
      <td>-0.06425</td>
      <td>0.52037</td>
      <td>0.68387</td>
      <td>0.05829</td>
      <td>0.48574</td>
      <td>0.64915</td>
      <td>0.34144</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.49730</td>
      <td>0.33368</td>
      <td>-0.26985</td>
      <td>0.47359</td>
      <td>0.32395</td>
      <td>0.04135</td>
      <td>0.44777</td>
      <td>0.37535</td>
      <td>-0.34396</td>
      <td>0.42869</td>
      <td>...</td>
      <td>-0.04885</td>
      <td>0.51161</td>
      <td>0.59192</td>
      <td>-0.04885</td>
      <td>0.52020</td>
      <td>0.68466</td>
      <td>0.09371</td>
      <td>0.48592</td>
      <td>0.64915</td>
      <td>0.40899</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>279</th>
      <td>0.47098</td>
      <td>0.46439</td>
      <td>-0.32834</td>
      <td>0.45636</td>
      <td>0.44889</td>
      <td>-0.08171</td>
      <td>0.40872</td>
      <td>0.47942</td>
      <td>-0.42104</td>
      <td>0.40406</td>
      <td>...</td>
      <td>-0.21771</td>
      <td>0.46455</td>
      <td>0.63946</td>
      <td>-0.21771</td>
      <td>0.51730</td>
      <td>0.68033</td>
      <td>-0.02112</td>
      <td>0.48049</td>
      <td>0.64828</td>
      <td>0.24903</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.47114</td>
      <td>0.46399</td>
      <td>-0.32062</td>
      <td>0.45625</td>
      <td>0.45231</td>
      <td>-0.06744</td>
      <td>0.41266</td>
      <td>0.47240</td>
      <td>-0.41454</td>
      <td>0.40383</td>
      <td>...</td>
      <td>-0.22115</td>
      <td>0.46366</td>
      <td>0.64073</td>
      <td>-0.22115</td>
      <td>0.51731</td>
      <td>0.68019</td>
      <td>-0.02693</td>
      <td>0.48110</td>
      <td>0.64857</td>
      <td>0.24750</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.47123</td>
      <td>0.46479</td>
      <td>-0.32704</td>
      <td>0.45534</td>
      <td>0.45008</td>
      <td>-0.07413</td>
      <td>0.41265</td>
      <td>0.47051</td>
      <td>-0.42048</td>
      <td>0.40275</td>
      <td>...</td>
      <td>-0.21586</td>
      <td>0.46293</td>
      <td>0.64137</td>
      <td>-0.21586</td>
      <td>0.51733</td>
      <td>0.68019</td>
      <td>-0.02253</td>
      <td>0.48310</td>
      <td>0.64868</td>
      <td>0.25200</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.47110</td>
      <td>0.46382</td>
      <td>-0.32114</td>
      <td>0.45573</td>
      <td>0.44859</td>
      <td>-0.06392</td>
      <td>0.41258</td>
      <td>0.46938</td>
      <td>-0.41445</td>
      <td>0.40282</td>
      <td>...</td>
      <td>-0.21477</td>
      <td>0.46297</td>
      <td>0.64213</td>
      <td>-0.21477</td>
      <td>0.51753</td>
      <td>0.68020</td>
      <td>-0.01696</td>
      <td>0.48672</td>
      <td>0.64867</td>
      <td>0.25650</td>
    </tr>
    <tr>
      <th>283</th>
      <td>0.47118</td>
      <td>0.46335</td>
      <td>-0.31966</td>
      <td>0.45575</td>
      <td>0.44864</td>
      <td>-0.06080</td>
      <td>0.41311</td>
      <td>0.46897</td>
      <td>-0.41330</td>
      <td>0.40313</td>
      <td>...</td>
      <td>-0.20945</td>
      <td>0.46302</td>
      <td>0.64272</td>
      <td>-0.20945</td>
      <td>0.51785</td>
      <td>0.68020</td>
      <td>-0.01710</td>
      <td>0.48742</td>
      <td>0.64858</td>
      <td>0.25786</td>
    </tr>
  </tbody>
</table>
<p>284 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand45_1 = pd.read_csv('datacsv\\sqaut_bad_hand45_1.csv')
sqaut_bad_hand45_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.49380</td>
      <td>0.32318</td>
      <td>-0.24868</td>
      <td>0.46307</td>
      <td>0.33099</td>
      <td>0.09431</td>
      <td>0.42272</td>
      <td>0.30835</td>
      <td>-0.38302</td>
      <td>0.39716</td>
      <td>...</td>
      <td>-0.08015</td>
      <td>0.49922</td>
      <td>0.67093</td>
      <td>-0.08015</td>
      <td>0.52407</td>
      <td>0.79588</td>
      <td>0.06954</td>
      <td>0.46655</td>
      <td>0.76053</td>
      <td>0.38485</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50380</td>
      <td>0.32606</td>
      <td>-0.22903</td>
      <td>0.45607</td>
      <td>0.33400</td>
      <td>0.10102</td>
      <td>0.44246</td>
      <td>0.31589</td>
      <td>-0.39179</td>
      <td>0.39613</td>
      <td>...</td>
      <td>-0.12970</td>
      <td>0.49958</td>
      <td>0.67956</td>
      <td>-0.12970</td>
      <td>0.52425</td>
      <td>0.79501</td>
      <td>0.04997</td>
      <td>0.46869</td>
      <td>0.76069</td>
      <td>0.24802</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50488</td>
      <td>0.33273</td>
      <td>-0.22918</td>
      <td>0.45522</td>
      <td>0.34275</td>
      <td>0.10309</td>
      <td>0.44710</td>
      <td>0.31768</td>
      <td>-0.40063</td>
      <td>0.39500</td>
      <td>...</td>
      <td>-0.13134</td>
      <td>0.49965</td>
      <td>0.68671</td>
      <td>-0.13134</td>
      <td>0.52439</td>
      <td>0.79513</td>
      <td>0.05266</td>
      <td>0.46990</td>
      <td>0.76264</td>
      <td>0.25907</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50546</td>
      <td>0.33636</td>
      <td>-0.23117</td>
      <td>0.45534</td>
      <td>0.34391</td>
      <td>0.10342</td>
      <td>0.44376</td>
      <td>0.32436</td>
      <td>-0.39797</td>
      <td>0.39502</td>
      <td>...</td>
      <td>-0.12602</td>
      <td>0.49965</td>
      <td>0.68774</td>
      <td>-0.12602</td>
      <td>0.52497</td>
      <td>0.79539</td>
      <td>0.04755</td>
      <td>0.47247</td>
      <td>0.76261</td>
      <td>0.26100</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50436</td>
      <td>0.34114</td>
      <td>-0.23291</td>
      <td>0.45543</td>
      <td>0.35223</td>
      <td>0.10278</td>
      <td>0.44273</td>
      <td>0.32904</td>
      <td>-0.39732</td>
      <td>0.39288</td>
      <td>...</td>
      <td>-0.12592</td>
      <td>0.49970</td>
      <td>0.68831</td>
      <td>-0.12592</td>
      <td>0.52526</td>
      <td>0.79480</td>
      <td>0.04761</td>
      <td>0.46814</td>
      <td>0.76258</td>
      <td>0.26457</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>306</th>
      <td>0.53126</td>
      <td>0.31417</td>
      <td>-0.18584</td>
      <td>0.46498</td>
      <td>0.32115</td>
      <td>0.08763</td>
      <td>0.53902</td>
      <td>0.42152</td>
      <td>-0.22650</td>
      <td>0.47269</td>
      <td>...</td>
      <td>-0.08140</td>
      <td>0.51825</td>
      <td>0.67039</td>
      <td>-0.08140</td>
      <td>0.53427</td>
      <td>0.79886</td>
      <td>-0.01361</td>
      <td>0.47575</td>
      <td>0.76239</td>
      <td>0.29682</td>
    </tr>
    <tr>
      <th>307</th>
      <td>0.53125</td>
      <td>0.31418</td>
      <td>-0.18638</td>
      <td>0.46551</td>
      <td>0.32165</td>
      <td>0.08699</td>
      <td>0.53913</td>
      <td>0.42151</td>
      <td>-0.22452</td>
      <td>0.47369</td>
      <td>...</td>
      <td>-0.08080</td>
      <td>0.51815</td>
      <td>0.67038</td>
      <td>-0.08080</td>
      <td>0.53388</td>
      <td>0.79886</td>
      <td>-0.00861</td>
      <td>0.47576</td>
      <td>0.76239</td>
      <td>0.29406</td>
    </tr>
    <tr>
      <th>308</th>
      <td>0.53124</td>
      <td>0.31420</td>
      <td>-0.18507</td>
      <td>0.46562</td>
      <td>0.32204</td>
      <td>0.08709</td>
      <td>0.53921</td>
      <td>0.42149</td>
      <td>-0.22242</td>
      <td>0.47375</td>
      <td>...</td>
      <td>-0.08046</td>
      <td>0.51804</td>
      <td>0.67032</td>
      <td>-0.08046</td>
      <td>0.53362</td>
      <td>0.79886</td>
      <td>-0.00476</td>
      <td>0.47575</td>
      <td>0.76239</td>
      <td>0.29270</td>
    </tr>
    <tr>
      <th>309</th>
      <td>0.53123</td>
      <td>0.31417</td>
      <td>-0.18154</td>
      <td>0.46557</td>
      <td>0.32204</td>
      <td>0.08826</td>
      <td>0.53933</td>
      <td>0.42148</td>
      <td>-0.21523</td>
      <td>0.47352</td>
      <td>...</td>
      <td>-0.08049</td>
      <td>0.51794</td>
      <td>0.67039</td>
      <td>-0.08049</td>
      <td>0.53354</td>
      <td>0.79898</td>
      <td>-0.00452</td>
      <td>0.47568</td>
      <td>0.76210</td>
      <td>0.29531</td>
    </tr>
    <tr>
      <th>310</th>
      <td>0.53124</td>
      <td>0.31451</td>
      <td>-0.18524</td>
      <td>0.46552</td>
      <td>0.32279</td>
      <td>0.08546</td>
      <td>0.53958</td>
      <td>0.42168</td>
      <td>-0.22046</td>
      <td>0.47335</td>
      <td>...</td>
      <td>-0.07918</td>
      <td>0.51782</td>
      <td>0.67039</td>
      <td>-0.07918</td>
      <td>0.53332</td>
      <td>0.79908</td>
      <td>-0.00290</td>
      <td>0.47565</td>
      <td>0.76215</td>
      <td>0.29600</td>
    </tr>
  </tbody>
</table>
<p>311 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand60_1 = pd.read_csv('datacsv\\sqaut_bad_hand60_1.csv')
sqaut_bad_hand60_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.49486</td>
      <td>0.33853</td>
      <td>-0.19779</td>
      <td>0.42043</td>
      <td>0.34094</td>
      <td>0.07012</td>
      <td>0.44989</td>
      <td>0.33702</td>
      <td>-0.39562</td>
      <td>0.36792</td>
      <td>...</td>
      <td>-0.05476</td>
      <td>0.48718</td>
      <td>0.68741</td>
      <td>-0.05476</td>
      <td>0.50817</td>
      <td>0.79703</td>
      <td>0.15863</td>
      <td>0.41503</td>
      <td>0.78156</td>
      <td>0.31614</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.49349</td>
      <td>0.33854</td>
      <td>-0.19325</td>
      <td>0.42016</td>
      <td>0.34787</td>
      <td>0.07007</td>
      <td>0.45202</td>
      <td>0.32242</td>
      <td>-0.39248</td>
      <td>0.36749</td>
      <td>...</td>
      <td>-0.04455</td>
      <td>0.48743</td>
      <td>0.68734</td>
      <td>-0.04455</td>
      <td>0.50850</td>
      <td>0.79691</td>
      <td>0.20064</td>
      <td>0.41560</td>
      <td>0.77989</td>
      <td>0.27901</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.49263</td>
      <td>0.34257</td>
      <td>-0.19278</td>
      <td>0.42020</td>
      <td>0.35516</td>
      <td>0.06594</td>
      <td>0.45231</td>
      <td>0.32276</td>
      <td>-0.38609</td>
      <td>0.36681</td>
      <td>...</td>
      <td>-0.03346</td>
      <td>0.48742</td>
      <td>0.68915</td>
      <td>-0.03346</td>
      <td>0.50850</td>
      <td>0.79659</td>
      <td>0.22062</td>
      <td>0.41560</td>
      <td>0.77980</td>
      <td>0.28378</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.49180</td>
      <td>0.34419</td>
      <td>-0.19201</td>
      <td>0.42033</td>
      <td>0.35768</td>
      <td>0.06657</td>
      <td>0.45444</td>
      <td>0.32480</td>
      <td>-0.38707</td>
      <td>0.36672</td>
      <td>...</td>
      <td>-0.03432</td>
      <td>0.48737</td>
      <td>0.68912</td>
      <td>-0.03432</td>
      <td>0.50856</td>
      <td>0.79545</td>
      <td>0.20333</td>
      <td>0.41572</td>
      <td>0.77973</td>
      <td>0.28383</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.49025</td>
      <td>0.35073</td>
      <td>-0.18739</td>
      <td>0.42031</td>
      <td>0.36467</td>
      <td>0.06715</td>
      <td>0.44393</td>
      <td>0.33170</td>
      <td>-0.36173</td>
      <td>0.36964</td>
      <td>...</td>
      <td>-0.10168</td>
      <td>0.48674</td>
      <td>0.69008</td>
      <td>-0.10168</td>
      <td>0.50801</td>
      <td>0.79028</td>
      <td>0.16172</td>
      <td>0.41577</td>
      <td>0.77967</td>
      <td>0.27083</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>318</th>
      <td>0.50670</td>
      <td>0.32102</td>
      <td>-0.13215</td>
      <td>0.41685</td>
      <td>0.32513</td>
      <td>-0.01662</td>
      <td>0.51768</td>
      <td>0.42787</td>
      <td>-0.11597</td>
      <td>0.40922</td>
      <td>...</td>
      <td>-0.02821</td>
      <td>0.49486</td>
      <td>0.67004</td>
      <td>-0.02821</td>
      <td>0.51046</td>
      <td>0.79557</td>
      <td>0.11126</td>
      <td>0.41461</td>
      <td>0.77932</td>
      <td>0.25229</td>
    </tr>
    <tr>
      <th>319</th>
      <td>0.50669</td>
      <td>0.32102</td>
      <td>-0.13564</td>
      <td>0.41689</td>
      <td>0.32508</td>
      <td>-0.01491</td>
      <td>0.51739</td>
      <td>0.42762</td>
      <td>-0.11823</td>
      <td>0.40883</td>
      <td>...</td>
      <td>-0.02810</td>
      <td>0.49467</td>
      <td>0.67057</td>
      <td>-0.02810</td>
      <td>0.51050</td>
      <td>0.79638</td>
      <td>0.10671</td>
      <td>0.41462</td>
      <td>0.77931</td>
      <td>0.25223</td>
    </tr>
    <tr>
      <th>320</th>
      <td>0.50676</td>
      <td>0.32106</td>
      <td>-0.14039</td>
      <td>0.41703</td>
      <td>0.32496</td>
      <td>-0.01663</td>
      <td>0.51718</td>
      <td>0.42743</td>
      <td>-0.12019</td>
      <td>0.40865</td>
      <td>...</td>
      <td>-0.02798</td>
      <td>0.49461</td>
      <td>0.67056</td>
      <td>-0.02798</td>
      <td>0.51050</td>
      <td>0.79639</td>
      <td>0.09908</td>
      <td>0.41475</td>
      <td>0.77922</td>
      <td>0.25217</td>
    </tr>
    <tr>
      <th>321</th>
      <td>0.50697</td>
      <td>0.32182</td>
      <td>-0.13999</td>
      <td>0.41707</td>
      <td>0.32513</td>
      <td>-0.02137</td>
      <td>0.51700</td>
      <td>0.42843</td>
      <td>-0.11454</td>
      <td>0.40850</td>
      <td>...</td>
      <td>-0.02571</td>
      <td>0.49460</td>
      <td>0.67081</td>
      <td>-0.02571</td>
      <td>0.51061</td>
      <td>0.79678</td>
      <td>0.09969</td>
      <td>0.41499</td>
      <td>0.77924</td>
      <td>0.25194</td>
    </tr>
    <tr>
      <th>322</th>
      <td>0.50699</td>
      <td>0.32180</td>
      <td>-0.14099</td>
      <td>0.41710</td>
      <td>0.32492</td>
      <td>-0.01873</td>
      <td>0.51688</td>
      <td>0.42803</td>
      <td>-0.11548</td>
      <td>0.40830</td>
      <td>...</td>
      <td>-0.02584</td>
      <td>0.49418</td>
      <td>0.67089</td>
      <td>-0.02584</td>
      <td>0.51055</td>
      <td>0.79664</td>
      <td>0.10040</td>
      <td>0.41502</td>
      <td>0.77919</td>
      <td>0.25664</td>
    </tr>
  </tbody>
</table>
<p>323 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand90_1 = pd.read_csv('datacsv\\sqaut_bad_hand90_1.csv')
sqaut_bad_hand90_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54183</td>
      <td>0.32745</td>
      <td>-0.09736</td>
      <td>0.45993</td>
      <td>0.32474</td>
      <td>-0.08688</td>
      <td>0.56313</td>
      <td>0.37985</td>
      <td>-0.25066</td>
      <td>0.43747</td>
      <td>...</td>
      <td>-0.24762</td>
      <td>0.53774</td>
      <td>0.56878</td>
      <td>-0.24762</td>
      <td>0.54678</td>
      <td>0.65327</td>
      <td>-0.03120</td>
      <td>0.46424</td>
      <td>0.66075</td>
      <td>-0.06580</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54181</td>
      <td>0.32801</td>
      <td>-0.09296</td>
      <td>0.45989</td>
      <td>0.32476</td>
      <td>-0.08244</td>
      <td>0.56325</td>
      <td>0.37983</td>
      <td>-0.23942</td>
      <td>0.43741</td>
      <td>...</td>
      <td>-0.15203</td>
      <td>0.53775</td>
      <td>0.57059</td>
      <td>-0.15203</td>
      <td>0.54699</td>
      <td>0.65345</td>
      <td>0.10970</td>
      <td>0.46400</td>
      <td>0.66179</td>
      <td>-0.02545</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54143</td>
      <td>0.32897</td>
      <td>-0.08692</td>
      <td>0.45989</td>
      <td>0.32543</td>
      <td>-0.07802</td>
      <td>0.56318</td>
      <td>0.37852</td>
      <td>-0.22837</td>
      <td>0.43703</td>
      <td>...</td>
      <td>-0.14485</td>
      <td>0.53776</td>
      <td>0.57097</td>
      <td>-0.14485</td>
      <td>0.54713</td>
      <td>0.65335</td>
      <td>0.10700</td>
      <td>0.46358</td>
      <td>0.66329</td>
      <td>0.00357</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54123</td>
      <td>0.32961</td>
      <td>-0.08536</td>
      <td>0.45989</td>
      <td>0.32585</td>
      <td>-0.07639</td>
      <td>0.56314</td>
      <td>0.37805</td>
      <td>-0.22591</td>
      <td>0.43688</td>
      <td>...</td>
      <td>-0.14520</td>
      <td>0.53777</td>
      <td>0.57124</td>
      <td>-0.14520</td>
      <td>0.54722</td>
      <td>0.65294</td>
      <td>0.11006</td>
      <td>0.46333</td>
      <td>0.66393</td>
      <td>0.00643</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54046</td>
      <td>0.33238</td>
      <td>-0.08654</td>
      <td>0.45981</td>
      <td>0.32891</td>
      <td>-0.07670</td>
      <td>0.56278</td>
      <td>0.37777</td>
      <td>-0.23713</td>
      <td>0.43674</td>
      <td>...</td>
      <td>-0.23720</td>
      <td>0.53792</td>
      <td>0.57047</td>
      <td>-0.23720</td>
      <td>0.54716</td>
      <td>0.65302</td>
      <td>0.00837</td>
      <td>0.46315</td>
      <td>0.66461</td>
      <td>-0.01505</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>342</th>
      <td>0.54228</td>
      <td>0.31867</td>
      <td>-0.08688</td>
      <td>0.46302</td>
      <td>0.31280</td>
      <td>-0.11691</td>
      <td>0.54846</td>
      <td>0.39900</td>
      <td>-0.03975</td>
      <td>0.45663</td>
      <td>...</td>
      <td>0.08981</td>
      <td>0.53724</td>
      <td>0.56254</td>
      <td>0.08981</td>
      <td>0.54851</td>
      <td>0.65447</td>
      <td>0.26880</td>
      <td>0.46030</td>
      <td>0.66113</td>
      <td>0.17444</td>
    </tr>
    <tr>
      <th>343</th>
      <td>0.54238</td>
      <td>0.31876</td>
      <td>-0.08758</td>
      <td>0.46308</td>
      <td>0.31278</td>
      <td>-0.11768</td>
      <td>0.54843</td>
      <td>0.39922</td>
      <td>-0.04038</td>
      <td>0.45663</td>
      <td>...</td>
      <td>0.08983</td>
      <td>0.53715</td>
      <td>0.56322</td>
      <td>0.08983</td>
      <td>0.54839</td>
      <td>0.65499</td>
      <td>0.27047</td>
      <td>0.46029</td>
      <td>0.66098</td>
      <td>0.17647</td>
    </tr>
    <tr>
      <th>344</th>
      <td>0.54250</td>
      <td>0.31825</td>
      <td>-0.08592</td>
      <td>0.46320</td>
      <td>0.31195</td>
      <td>-0.11467</td>
      <td>0.54848</td>
      <td>0.39894</td>
      <td>-0.03950</td>
      <td>0.45665</td>
      <td>...</td>
      <td>0.07940</td>
      <td>0.53712</td>
      <td>0.56318</td>
      <td>0.07940</td>
      <td>0.54842</td>
      <td>0.65497</td>
      <td>0.25831</td>
      <td>0.46030</td>
      <td>0.66013</td>
      <td>0.17893</td>
    </tr>
    <tr>
      <th>345</th>
      <td>0.54253</td>
      <td>0.31832</td>
      <td>-0.08567</td>
      <td>0.46326</td>
      <td>0.31195</td>
      <td>-0.11451</td>
      <td>0.54849</td>
      <td>0.39917</td>
      <td>-0.03940</td>
      <td>0.45666</td>
      <td>...</td>
      <td>0.08074</td>
      <td>0.53712</td>
      <td>0.56330</td>
      <td>0.08074</td>
      <td>0.54836</td>
      <td>0.65496</td>
      <td>0.26638</td>
      <td>0.46029</td>
      <td>0.66014</td>
      <td>0.17926</td>
    </tr>
    <tr>
      <th>346</th>
      <td>0.54250</td>
      <td>0.31858</td>
      <td>-0.08638</td>
      <td>0.46326</td>
      <td>0.31196</td>
      <td>-0.11496</td>
      <td>0.54847</td>
      <td>0.39934</td>
      <td>-0.03967</td>
      <td>0.45666</td>
      <td>...</td>
      <td>0.08140</td>
      <td>0.53712</td>
      <td>0.56341</td>
      <td>0.08140</td>
      <td>0.54834</td>
      <td>0.65534</td>
      <td>0.26551</td>
      <td>0.46029</td>
      <td>0.66017</td>
      <td>0.17572</td>
    </tr>
  </tbody>
</table>
<p>347 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand105_1 = pd.read_csv('datacsv\\sqaut_bad_hand105_1.csv')
sqaut_bad_hand105_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.57912</td>
      <td>0.34391</td>
      <td>0.07040</td>
      <td>0.50597</td>
      <td>0.33593</td>
      <td>-0.17673</td>
      <td>0.63259</td>
      <td>0.33716</td>
      <td>-0.01344</td>
      <td>0.53929</td>
      <td>...</td>
      <td>0.05329</td>
      <td>0.59554</td>
      <td>0.66411</td>
      <td>0.05329</td>
      <td>0.58634</td>
      <td>0.77920</td>
      <td>0.21944</td>
      <td>0.49442</td>
      <td>0.79366</td>
      <td>0.09712</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.57913</td>
      <td>0.34556</td>
      <td>0.07301</td>
      <td>0.50601</td>
      <td>0.33695</td>
      <td>-0.17404</td>
      <td>0.63261</td>
      <td>0.33891</td>
      <td>0.06382</td>
      <td>0.53833</td>
      <td>...</td>
      <td>0.04122</td>
      <td>0.59914</td>
      <td>0.68622</td>
      <td>0.04122</td>
      <td>0.58589</td>
      <td>0.77767</td>
      <td>0.32477</td>
      <td>0.49307</td>
      <td>0.79979</td>
      <td>0.10957</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.57987</td>
      <td>0.35604</td>
      <td>0.07135</td>
      <td>0.50606</td>
      <td>0.34531</td>
      <td>-0.17157</td>
      <td>0.63327</td>
      <td>0.34081</td>
      <td>0.05394</td>
      <td>0.53736</td>
      <td>...</td>
      <td>0.01649</td>
      <td>0.60502</td>
      <td>0.69518</td>
      <td>0.01649</td>
      <td>0.58474</td>
      <td>0.77681</td>
      <td>0.32315</td>
      <td>0.49319</td>
      <td>0.79953</td>
      <td>0.17754</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.58045</td>
      <td>0.35701</td>
      <td>0.06445</td>
      <td>0.50606</td>
      <td>0.34659</td>
      <td>-0.17438</td>
      <td>0.63348</td>
      <td>0.34566</td>
      <td>0.05468</td>
      <td>0.53576</td>
      <td>...</td>
      <td>0.01922</td>
      <td>0.60618</td>
      <td>0.68872</td>
      <td>0.01922</td>
      <td>0.58403</td>
      <td>0.77676</td>
      <td>0.28461</td>
      <td>0.49321</td>
      <td>0.79797</td>
      <td>0.19925</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.58150</td>
      <td>0.36676</td>
      <td>0.06188</td>
      <td>0.50610</td>
      <td>0.35640</td>
      <td>-0.17880</td>
      <td>0.63470</td>
      <td>0.35026</td>
      <td>0.05664</td>
      <td>0.53576</td>
      <td>...</td>
      <td>-0.02165</td>
      <td>0.60907</td>
      <td>0.68820</td>
      <td>-0.02165</td>
      <td>0.58385</td>
      <td>0.77676</td>
      <td>0.24905</td>
      <td>0.49325</td>
      <td>0.79805</td>
      <td>0.22221</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>318</th>
      <td>0.58638</td>
      <td>0.32806</td>
      <td>0.00390</td>
      <td>0.49528</td>
      <td>0.31800</td>
      <td>-0.13251</td>
      <td>0.59684</td>
      <td>0.42621</td>
      <td>0.06755</td>
      <td>0.48606</td>
      <td>...</td>
      <td>0.13644</td>
      <td>0.57095</td>
      <td>0.65327</td>
      <td>0.13644</td>
      <td>0.58314</td>
      <td>0.77440</td>
      <td>0.32961</td>
      <td>0.49115</td>
      <td>0.79180</td>
      <td>0.10929</td>
    </tr>
    <tr>
      <th>319</th>
      <td>0.58631</td>
      <td>0.32803</td>
      <td>0.00076</td>
      <td>0.49528</td>
      <td>0.31807</td>
      <td>-0.13474</td>
      <td>0.59716</td>
      <td>0.42637</td>
      <td>0.06750</td>
      <td>0.48604</td>
      <td>...</td>
      <td>0.13490</td>
      <td>0.57106</td>
      <td>0.65340</td>
      <td>0.13490</td>
      <td>0.58314</td>
      <td>0.77497</td>
      <td>0.32212</td>
      <td>0.49155</td>
      <td>0.79306</td>
      <td>0.11035</td>
    </tr>
    <tr>
      <th>320</th>
      <td>0.58596</td>
      <td>0.32804</td>
      <td>-0.00904</td>
      <td>0.49508</td>
      <td>0.31824</td>
      <td>-0.14477</td>
      <td>0.59733</td>
      <td>0.42695</td>
      <td>0.06179</td>
      <td>0.48604</td>
      <td>...</td>
      <td>0.13792</td>
      <td>0.57100</td>
      <td>0.65339</td>
      <td>0.13792</td>
      <td>0.58301</td>
      <td>0.77490</td>
      <td>0.32600</td>
      <td>0.49143</td>
      <td>0.79319</td>
      <td>0.11071</td>
    </tr>
    <tr>
      <th>321</th>
      <td>0.58595</td>
      <td>0.32859</td>
      <td>-0.00691</td>
      <td>0.49500</td>
      <td>0.31938</td>
      <td>-0.14087</td>
      <td>0.59744</td>
      <td>0.42802</td>
      <td>0.06159</td>
      <td>0.48617</td>
      <td>...</td>
      <td>0.13595</td>
      <td>0.57082</td>
      <td>0.65362</td>
      <td>0.13595</td>
      <td>0.58308</td>
      <td>0.77529</td>
      <td>0.31669</td>
      <td>0.49064</td>
      <td>0.79397</td>
      <td>0.08713</td>
    </tr>
    <tr>
      <th>322</th>
      <td>0.58592</td>
      <td>0.32858</td>
      <td>-0.00714</td>
      <td>0.49499</td>
      <td>0.31937</td>
      <td>-0.14199</td>
      <td>0.59754</td>
      <td>0.42803</td>
      <td>0.06103</td>
      <td>0.48635</td>
      <td>...</td>
      <td>0.13573</td>
      <td>0.57081</td>
      <td>0.65352</td>
      <td>0.13573</td>
      <td>0.58297</td>
      <td>0.77534</td>
      <td>0.31594</td>
      <td>0.49065</td>
      <td>0.79399</td>
      <td>0.08873</td>
    </tr>
  </tbody>
</table>
<p>323 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand135_1 = pd.read_csv('datacsv\\sqaut_bad_hand135_1.csv')
sqaut_bad_hand135_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54817</td>
      <td>0.33867</td>
      <td>0.08550</td>
      <td>0.49428</td>
      <td>0.32270</td>
      <td>-0.22506</td>
      <td>0.60772</td>
      <td>0.34316</td>
      <td>0.12258</td>
      <td>0.55762</td>
      <td>...</td>
      <td>0.20645</td>
      <td>0.55626</td>
      <td>0.65101</td>
      <td>0.20645</td>
      <td>0.53809</td>
      <td>0.76552</td>
      <td>0.40564</td>
      <td>0.47355</td>
      <td>0.79629</td>
      <td>0.04758</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54782</td>
      <td>0.33905</td>
      <td>0.08318</td>
      <td>0.49283</td>
      <td>0.32563</td>
      <td>-0.22009</td>
      <td>0.60874</td>
      <td>0.33927</td>
      <td>0.13970</td>
      <td>0.54826</td>
      <td>...</td>
      <td>0.13012</td>
      <td>0.55775</td>
      <td>0.65668</td>
      <td>0.13012</td>
      <td>0.53736</td>
      <td>0.76632</td>
      <td>0.32866</td>
      <td>0.47477</td>
      <td>0.79762</td>
      <td>0.08181</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54703</td>
      <td>0.34266</td>
      <td>0.07467</td>
      <td>0.49225</td>
      <td>0.33414</td>
      <td>-0.21987</td>
      <td>0.60854</td>
      <td>0.33969</td>
      <td>0.13784</td>
      <td>0.54805</td>
      <td>...</td>
      <td>0.12211</td>
      <td>0.55981</td>
      <td>0.65833</td>
      <td>0.12211</td>
      <td>0.53670</td>
      <td>0.76637</td>
      <td>0.29915</td>
      <td>0.47526</td>
      <td>0.79727</td>
      <td>0.15196</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54614</td>
      <td>0.34329</td>
      <td>0.07151</td>
      <td>0.49213</td>
      <td>0.33478</td>
      <td>-0.22015</td>
      <td>0.60851</td>
      <td>0.33968</td>
      <td>0.13502</td>
      <td>0.54859</td>
      <td>...</td>
      <td>0.13062</td>
      <td>0.56070</td>
      <td>0.65791</td>
      <td>0.13062</td>
      <td>0.53646</td>
      <td>0.76644</td>
      <td>0.30213</td>
      <td>0.47621</td>
      <td>0.79631</td>
      <td>0.16375</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54781</td>
      <td>0.35133</td>
      <td>0.07261</td>
      <td>0.49190</td>
      <td>0.34276</td>
      <td>-0.22029</td>
      <td>0.61283</td>
      <td>0.34302</td>
      <td>0.13899</td>
      <td>0.54923</td>
      <td>...</td>
      <td>0.11833</td>
      <td>0.56275</td>
      <td>0.65980</td>
      <td>0.11833</td>
      <td>0.53602</td>
      <td>0.76656</td>
      <td>0.29941</td>
      <td>0.47603</td>
      <td>0.79626</td>
      <td>0.20796</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>306</th>
      <td>0.53531</td>
      <td>0.31702</td>
      <td>0.07371</td>
      <td>0.47227</td>
      <td>0.31144</td>
      <td>-0.22141</td>
      <td>0.52915</td>
      <td>0.42135</td>
      <td>0.10870</td>
      <td>0.46151</td>
      <td>...</td>
      <td>0.20289</td>
      <td>0.53063</td>
      <td>0.64278</td>
      <td>0.20289</td>
      <td>0.52621</td>
      <td>0.75636</td>
      <td>0.36941</td>
      <td>0.46807</td>
      <td>0.79714</td>
      <td>0.04776</td>
    </tr>
    <tr>
      <th>307</th>
      <td>0.53445</td>
      <td>0.31693</td>
      <td>0.07512</td>
      <td>0.47231</td>
      <td>0.31175</td>
      <td>-0.22321</td>
      <td>0.52799</td>
      <td>0.42131</td>
      <td>0.10953</td>
      <td>0.46148</td>
      <td>...</td>
      <td>0.20080</td>
      <td>0.53066</td>
      <td>0.64280</td>
      <td>0.20080</td>
      <td>0.52640</td>
      <td>0.75637</td>
      <td>0.36137</td>
      <td>0.46808</td>
      <td>0.79772</td>
      <td>0.05552</td>
    </tr>
    <tr>
      <th>308</th>
      <td>0.53399</td>
      <td>0.31676</td>
      <td>0.07557</td>
      <td>0.47235</td>
      <td>0.31196</td>
      <td>-0.22381</td>
      <td>0.52744</td>
      <td>0.42122</td>
      <td>0.10998</td>
      <td>0.46148</td>
      <td>...</td>
      <td>0.19883</td>
      <td>0.53069</td>
      <td>0.64278</td>
      <td>0.19883</td>
      <td>0.52640</td>
      <td>0.75636</td>
      <td>0.35089</td>
      <td>0.46817</td>
      <td>0.79803</td>
      <td>0.05996</td>
    </tr>
    <tr>
      <th>309</th>
      <td>0.53408</td>
      <td>0.31655</td>
      <td>0.07591</td>
      <td>0.47259</td>
      <td>0.31194</td>
      <td>-0.22462</td>
      <td>0.52771</td>
      <td>0.42118</td>
      <td>0.11153</td>
      <td>0.46144</td>
      <td>...</td>
      <td>0.19917</td>
      <td>0.53115</td>
      <td>0.64254</td>
      <td>0.19917</td>
      <td>0.52600</td>
      <td>0.75643</td>
      <td>0.35617</td>
      <td>0.46812</td>
      <td>0.79818</td>
      <td>0.04308</td>
    </tr>
    <tr>
      <th>310</th>
      <td>0.53419</td>
      <td>0.31665</td>
      <td>0.07570</td>
      <td>0.47260</td>
      <td>0.31236</td>
      <td>-0.22410</td>
      <td>0.52804</td>
      <td>0.42114</td>
      <td>0.11167</td>
      <td>0.46143</td>
      <td>...</td>
      <td>0.19697</td>
      <td>0.53112</td>
      <td>0.64257</td>
      <td>0.19697</td>
      <td>0.52570</td>
      <td>0.75675</td>
      <td>0.34894</td>
      <td>0.46816</td>
      <td>0.79821</td>
      <td>0.05675</td>
    </tr>
  </tbody>
</table>
<p>311 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand155_1 = pd.read_csv('datacsv\\sqaut_bad_hand155_1.csv')
sqaut_bad_hand155_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53086</td>
      <td>0.31978</td>
      <td>0.01476</td>
      <td>0.49753</td>
      <td>0.32385</td>
      <td>-0.24671</td>
      <td>0.56966</td>
      <td>0.36093</td>
      <td>0.07202</td>
      <td>0.53595</td>
      <td>...</td>
      <td>0.17011</td>
      <td>0.52645</td>
      <td>0.56332</td>
      <td>0.17011</td>
      <td>0.51716</td>
      <td>0.64494</td>
      <td>0.33833</td>
      <td>0.47581</td>
      <td>0.68423</td>
      <td>0.04427</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.52898</td>
      <td>0.31765</td>
      <td>0.03244</td>
      <td>0.49854</td>
      <td>0.32433</td>
      <td>-0.24785</td>
      <td>0.56914</td>
      <td>0.35620</td>
      <td>0.11533</td>
      <td>0.53776</td>
      <td>...</td>
      <td>0.20913</td>
      <td>0.52672</td>
      <td>0.56384</td>
      <td>0.20913</td>
      <td>0.51695</td>
      <td>0.64747</td>
      <td>0.38268</td>
      <td>0.47536</td>
      <td>0.68437</td>
      <td>0.06703</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.52883</td>
      <td>0.31903</td>
      <td>0.04674</td>
      <td>0.49884</td>
      <td>0.32505</td>
      <td>-0.23393</td>
      <td>0.57079</td>
      <td>0.35513</td>
      <td>0.12336</td>
      <td>0.54249</td>
      <td>...</td>
      <td>0.20824</td>
      <td>0.52712</td>
      <td>0.56406</td>
      <td>0.20824</td>
      <td>0.51632</td>
      <td>0.64890</td>
      <td>0.37236</td>
      <td>0.47480</td>
      <td>0.68445</td>
      <td>0.06346</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.52878</td>
      <td>0.32000</td>
      <td>0.04925</td>
      <td>0.49903</td>
      <td>0.32562</td>
      <td>-0.23085</td>
      <td>0.57175</td>
      <td>0.35468</td>
      <td>0.12400</td>
      <td>0.54433</td>
      <td>...</td>
      <td>0.20655</td>
      <td>0.52725</td>
      <td>0.56446</td>
      <td>0.20655</td>
      <td>0.51573</td>
      <td>0.65005</td>
      <td>0.36725</td>
      <td>0.47443</td>
      <td>0.68454</td>
      <td>0.06691</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52797</td>
      <td>0.32502</td>
      <td>0.04105</td>
      <td>0.49952</td>
      <td>0.32996</td>
      <td>-0.25353</td>
      <td>0.57297</td>
      <td>0.35446</td>
      <td>0.12109</td>
      <td>0.54883</td>
      <td>...</td>
      <td>0.23742</td>
      <td>0.52721</td>
      <td>0.56772</td>
      <td>0.23742</td>
      <td>0.51540</td>
      <td>0.65105</td>
      <td>0.42044</td>
      <td>0.47379</td>
      <td>0.68512</td>
      <td>0.12074</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>279</th>
      <td>0.54404</td>
      <td>0.45045</td>
      <td>-0.04729</td>
      <td>0.52498</td>
      <td>0.45781</td>
      <td>-0.29519</td>
      <td>0.60405</td>
      <td>0.45363</td>
      <td>-0.02189</td>
      <td>0.59002</td>
      <td>...</td>
      <td>0.01942</td>
      <td>0.57398</td>
      <td>0.59606</td>
      <td>0.01942</td>
      <td>0.52769</td>
      <td>0.64271</td>
      <td>0.18863</td>
      <td>0.47809</td>
      <td>0.67880</td>
      <td>0.00322</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.54325</td>
      <td>0.45003</td>
      <td>-0.04901</td>
      <td>0.52481</td>
      <td>0.45944</td>
      <td>-0.30019</td>
      <td>0.60346</td>
      <td>0.45336</td>
      <td>-0.02199</td>
      <td>0.58997</td>
      <td>...</td>
      <td>0.01823</td>
      <td>0.57423</td>
      <td>0.59667</td>
      <td>0.01823</td>
      <td>0.52528</td>
      <td>0.64150</td>
      <td>0.18089</td>
      <td>0.47811</td>
      <td>0.67842</td>
      <td>0.01458</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.54256</td>
      <td>0.44843</td>
      <td>-0.05146</td>
      <td>0.52517</td>
      <td>0.45926</td>
      <td>-0.30340</td>
      <td>0.60328</td>
      <td>0.45298</td>
      <td>-0.02281</td>
      <td>0.58991</td>
      <td>...</td>
      <td>0.01904</td>
      <td>0.57389</td>
      <td>0.59646</td>
      <td>0.01904</td>
      <td>0.52343</td>
      <td>0.64005</td>
      <td>0.20248</td>
      <td>0.47811</td>
      <td>0.67850</td>
      <td>0.02177</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.54265</td>
      <td>0.44700</td>
      <td>-0.04688</td>
      <td>0.52558</td>
      <td>0.45930</td>
      <td>-0.30148</td>
      <td>0.60429</td>
      <td>0.45343</td>
      <td>-0.01694</td>
      <td>0.59081</td>
      <td>...</td>
      <td>0.02612</td>
      <td>0.57417</td>
      <td>0.59642</td>
      <td>0.02612</td>
      <td>0.52361</td>
      <td>0.64093</td>
      <td>0.19232</td>
      <td>0.47826</td>
      <td>0.67855</td>
      <td>0.00150</td>
    </tr>
    <tr>
      <th>283</th>
      <td>0.54269</td>
      <td>0.44587</td>
      <td>-0.04846</td>
      <td>0.52592</td>
      <td>0.45949</td>
      <td>-0.30083</td>
      <td>0.60481</td>
      <td>0.45303</td>
      <td>-0.02062</td>
      <td>0.59086</td>
      <td>...</td>
      <td>0.02443</td>
      <td>0.57415</td>
      <td>0.59678</td>
      <td>0.02443</td>
      <td>0.52351</td>
      <td>0.64145</td>
      <td>0.18882</td>
      <td>0.47834</td>
      <td>0.67858</td>
      <td>0.00190</td>
    </tr>
  </tbody>
</table>
<p>284 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand180_1 = pd.read_csv('datacsv\\sqaut_bad_hand180_1.csv')
sqaut_bad_hand180_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.46405</td>
      <td>0.37883</td>
      <td>0.11201</td>
      <td>0.46591</td>
      <td>0.37873</td>
      <td>-0.22090</td>
      <td>0.50722</td>
      <td>0.43321</td>
      <td>0.15849</td>
      <td>0.52947</td>
      <td>...</td>
      <td>0.21634</td>
      <td>0.47803</td>
      <td>0.65821</td>
      <td>0.21634</td>
      <td>0.45467</td>
      <td>0.75316</td>
      <td>0.35677</td>
      <td>0.45674</td>
      <td>0.78406</td>
      <td>0.11042</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.46480</td>
      <td>0.37914</td>
      <td>0.10762</td>
      <td>0.46526</td>
      <td>0.38012</td>
      <td>-0.22906</td>
      <td>0.50906</td>
      <td>0.43051</td>
      <td>0.16495</td>
      <td>0.52913</td>
      <td>...</td>
      <td>0.22997</td>
      <td>0.47806</td>
      <td>0.65829</td>
      <td>0.22997</td>
      <td>0.45422</td>
      <td>0.75280</td>
      <td>0.38093</td>
      <td>0.45673</td>
      <td>0.78429</td>
      <td>0.13710</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.46479</td>
      <td>0.38153</td>
      <td>0.10538</td>
      <td>0.46508</td>
      <td>0.38238</td>
      <td>-0.22856</td>
      <td>0.51266</td>
      <td>0.42727</td>
      <td>0.16665</td>
      <td>0.52982</td>
      <td>...</td>
      <td>0.22699</td>
      <td>0.47873</td>
      <td>0.65903</td>
      <td>0.22699</td>
      <td>0.45428</td>
      <td>0.75588</td>
      <td>0.37359</td>
      <td>0.45678</td>
      <td>0.78431</td>
      <td>0.13468</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.46484</td>
      <td>0.38260</td>
      <td>0.10490</td>
      <td>0.46491</td>
      <td>0.38336</td>
      <td>-0.22775</td>
      <td>0.51420</td>
      <td>0.42609</td>
      <td>0.16617</td>
      <td>0.53033</td>
      <td>...</td>
      <td>0.22489</td>
      <td>0.47908</td>
      <td>0.65995</td>
      <td>0.22489</td>
      <td>0.45431</td>
      <td>0.75475</td>
      <td>0.37091</td>
      <td>0.45690</td>
      <td>0.78419</td>
      <td>0.13314</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.46566</td>
      <td>0.38550</td>
      <td>0.10449</td>
      <td>0.46539</td>
      <td>0.38679</td>
      <td>-0.22431</td>
      <td>0.51677</td>
      <td>0.42237</td>
      <td>0.16429</td>
      <td>0.53440</td>
      <td>...</td>
      <td>0.21531</td>
      <td>0.48241</td>
      <td>0.66268</td>
      <td>0.21531</td>
      <td>0.45489</td>
      <td>0.76033</td>
      <td>0.35372</td>
      <td>0.45697</td>
      <td>0.78404</td>
      <td>0.13003</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>292</th>
      <td>0.46799</td>
      <td>0.36856</td>
      <td>0.08780</td>
      <td>0.46030</td>
      <td>0.36974</td>
      <td>-0.23856</td>
      <td>0.46200</td>
      <td>0.46123</td>
      <td>0.10400</td>
      <td>0.45921</td>
      <td>...</td>
      <td>0.18319</td>
      <td>0.46827</td>
      <td>0.66394</td>
      <td>0.18319</td>
      <td>0.45238</td>
      <td>0.76465</td>
      <td>0.30255</td>
      <td>0.45396</td>
      <td>0.77997</td>
      <td>0.10056</td>
    </tr>
    <tr>
      <th>293</th>
      <td>0.46848</td>
      <td>0.36861</td>
      <td>0.08535</td>
      <td>0.45996</td>
      <td>0.36975</td>
      <td>-0.24068</td>
      <td>0.46268</td>
      <td>0.46127</td>
      <td>0.10289</td>
      <td>0.45968</td>
      <td>...</td>
      <td>0.18168</td>
      <td>0.46931</td>
      <td>0.66317</td>
      <td>0.18168</td>
      <td>0.45293</td>
      <td>0.76477</td>
      <td>0.30101</td>
      <td>0.45389</td>
      <td>0.77975</td>
      <td>0.10015</td>
    </tr>
    <tr>
      <th>294</th>
      <td>0.46847</td>
      <td>0.36909</td>
      <td>0.08484</td>
      <td>0.46018</td>
      <td>0.36962</td>
      <td>-0.23641</td>
      <td>0.46368</td>
      <td>0.46140</td>
      <td>0.10337</td>
      <td>0.46285</td>
      <td>...</td>
      <td>0.16462</td>
      <td>0.46914</td>
      <td>0.66037</td>
      <td>0.16462</td>
      <td>0.45342</td>
      <td>0.76491</td>
      <td>0.26528</td>
      <td>0.45397</td>
      <td>0.77978</td>
      <td>0.06147</td>
    </tr>
    <tr>
      <th>295</th>
      <td>0.46829</td>
      <td>0.36907</td>
      <td>0.08180</td>
      <td>0.46026</td>
      <td>0.36932</td>
      <td>-0.23809</td>
      <td>0.46353</td>
      <td>0.46147</td>
      <td>0.10228</td>
      <td>0.46243</td>
      <td>...</td>
      <td>0.17008</td>
      <td>0.46684</td>
      <td>0.65995</td>
      <td>0.17008</td>
      <td>0.45338</td>
      <td>0.76519</td>
      <td>0.27897</td>
      <td>0.45405</td>
      <td>0.78001</td>
      <td>0.06635</td>
    </tr>
    <tr>
      <th>296</th>
      <td>0.46819</td>
      <td>0.36906</td>
      <td>0.08011</td>
      <td>0.46046</td>
      <td>0.36891</td>
      <td>-0.23936</td>
      <td>0.46307</td>
      <td>0.46151</td>
      <td>0.10192</td>
      <td>0.46210</td>
      <td>...</td>
      <td>0.16938</td>
      <td>0.46604</td>
      <td>0.66024</td>
      <td>0.16938</td>
      <td>0.45334</td>
      <td>0.76523</td>
      <td>0.27728</td>
      <td>0.45407</td>
      <td>0.78009</td>
      <td>0.06333</td>
    </tr>
  </tbody>
</table>
<p>297 rows × 36 columns</p>
</div>




```python
sqaut_bad_0_1 = pd.read_csv('datacsv\\sqaut_bad_0_1.csv')
sqaut_bad_0_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.46470</td>
      <td>0.36128</td>
      <td>-0.17180</td>
      <td>0.46821</td>
      <td>0.37298</td>
      <td>0.13001</td>
      <td>0.42418</td>
      <td>0.37618</td>
      <td>-0.16386</td>
      <td>0.45263</td>
      <td>...</td>
      <td>-0.07755</td>
      <td>0.43546</td>
      <td>0.68326</td>
      <td>-0.07755</td>
      <td>0.47622</td>
      <td>0.81543</td>
      <td>-0.04392</td>
      <td>0.47666</td>
      <td>0.75776</td>
      <td>0.34321</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.46470</td>
      <td>0.36014</td>
      <td>-0.18433</td>
      <td>0.46474</td>
      <td>0.37103</td>
      <td>0.13001</td>
      <td>0.42950</td>
      <td>0.38601</td>
      <td>-0.24380</td>
      <td>0.44787</td>
      <td>...</td>
      <td>-0.09411</td>
      <td>0.43543</td>
      <td>0.68644</td>
      <td>-0.09411</td>
      <td>0.47514</td>
      <td>0.80942</td>
      <td>-0.04067</td>
      <td>0.47596</td>
      <td>0.75642</td>
      <td>0.31608</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.46451</td>
      <td>0.36147</td>
      <td>-0.20195</td>
      <td>0.46327</td>
      <td>0.37231</td>
      <td>0.10388</td>
      <td>0.43663</td>
      <td>0.38979</td>
      <td>-0.26011</td>
      <td>0.44659</td>
      <td>...</td>
      <td>-0.09448</td>
      <td>0.43476</td>
      <td>0.69118</td>
      <td>-0.09448</td>
      <td>0.47431</td>
      <td>0.80671</td>
      <td>-0.01186</td>
      <td>0.47489</td>
      <td>0.75543</td>
      <td>0.33582</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.46398</td>
      <td>0.36198</td>
      <td>-0.19364</td>
      <td>0.46278</td>
      <td>0.37232</td>
      <td>0.10935</td>
      <td>0.43568</td>
      <td>0.39457</td>
      <td>-0.24697</td>
      <td>0.44597</td>
      <td>...</td>
      <td>-0.10451</td>
      <td>0.43378</td>
      <td>0.69242</td>
      <td>-0.10451</td>
      <td>0.47426</td>
      <td>0.80568</td>
      <td>-0.02195</td>
      <td>0.47938</td>
      <td>0.76240</td>
      <td>0.33589</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.46307</td>
      <td>0.36300</td>
      <td>-0.20794</td>
      <td>0.46252</td>
      <td>0.37241</td>
      <td>0.10684</td>
      <td>0.43628</td>
      <td>0.39847</td>
      <td>-0.28565</td>
      <td>0.44391</td>
      <td>...</td>
      <td>-0.10378</td>
      <td>0.43255</td>
      <td>0.69742</td>
      <td>-0.10378</td>
      <td>0.47391</td>
      <td>0.80483</td>
      <td>-0.01850</td>
      <td>0.48348</td>
      <td>0.76209</td>
      <td>0.35345</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>341</th>
      <td>0.46870</td>
      <td>0.32107</td>
      <td>-0.18408</td>
      <td>0.46792</td>
      <td>0.33326</td>
      <td>0.13427</td>
      <td>0.43500</td>
      <td>0.38703</td>
      <td>-0.26418</td>
      <td>0.45512</td>
      <td>...</td>
      <td>-0.07165</td>
      <td>0.46237</td>
      <td>0.66116</td>
      <td>-0.07165</td>
      <td>0.46797</td>
      <td>0.79973</td>
      <td>-0.01783</td>
      <td>0.46724</td>
      <td>0.77494</td>
      <td>0.20023</td>
    </tr>
    <tr>
      <th>342</th>
      <td>0.46864</td>
      <td>0.32107</td>
      <td>-0.18485</td>
      <td>0.46797</td>
      <td>0.33184</td>
      <td>0.13427</td>
      <td>0.43017</td>
      <td>0.38763</td>
      <td>-0.15120</td>
      <td>0.45394</td>
      <td>...</td>
      <td>-0.05701</td>
      <td>0.46256</td>
      <td>0.66085</td>
      <td>-0.05701</td>
      <td>0.46797</td>
      <td>0.80068</td>
      <td>0.02422</td>
      <td>0.46724</td>
      <td>0.77343</td>
      <td>0.23642</td>
    </tr>
    <tr>
      <th>343</th>
      <td>0.46860</td>
      <td>0.32107</td>
      <td>-0.18504</td>
      <td>0.46800</td>
      <td>0.33105</td>
      <td>0.13411</td>
      <td>0.42869</td>
      <td>0.38789</td>
      <td>-0.14842</td>
      <td>0.45304</td>
      <td>...</td>
      <td>-0.05342</td>
      <td>0.46269</td>
      <td>0.66054</td>
      <td>-0.05342</td>
      <td>0.46797</td>
      <td>0.79966</td>
      <td>0.02969</td>
      <td>0.46720</td>
      <td>0.77247</td>
      <td>0.24294</td>
    </tr>
    <tr>
      <th>344</th>
      <td>0.46935</td>
      <td>0.32139</td>
      <td>-0.18131</td>
      <td>0.46694</td>
      <td>0.33185</td>
      <td>0.13836</td>
      <td>0.42926</td>
      <td>0.38983</td>
      <td>-0.15370</td>
      <td>0.44897</td>
      <td>...</td>
      <td>-0.06624</td>
      <td>0.46300</td>
      <td>0.66055</td>
      <td>-0.06624</td>
      <td>0.46874</td>
      <td>0.79974</td>
      <td>-0.00458</td>
      <td>0.46723</td>
      <td>0.77249</td>
      <td>0.21244</td>
    </tr>
    <tr>
      <th>345</th>
      <td>0.46934</td>
      <td>0.32130</td>
      <td>-0.18690</td>
      <td>0.46713</td>
      <td>0.33109</td>
      <td>0.14060</td>
      <td>0.42892</td>
      <td>0.39068</td>
      <td>-0.15393</td>
      <td>0.44934</td>
      <td>...</td>
      <td>-0.06652</td>
      <td>0.46299</td>
      <td>0.66057</td>
      <td>-0.06652</td>
      <td>0.46873</td>
      <td>0.80021</td>
      <td>-0.00373</td>
      <td>0.46713</td>
      <td>0.77260</td>
      <td>0.21307</td>
    </tr>
  </tbody>
</table>
<p>346 rows × 36 columns</p>
</div>




```python
sqaut_bad_25_1 = pd.read_csv('datacsv\\sqaut_bad_25_1.csv')
sqaut_bad_25_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.47437</td>
      <td>0.36557</td>
      <td>-0.21190</td>
      <td>0.46736</td>
      <td>0.36363</td>
      <td>0.13295</td>
      <td>0.42758</td>
      <td>0.41194</td>
      <td>-0.20922</td>
      <td>0.44554</td>
      <td>...</td>
      <td>-0.09609</td>
      <td>0.44035</td>
      <td>0.70831</td>
      <td>-0.09609</td>
      <td>0.49020</td>
      <td>0.80556</td>
      <td>0.04756</td>
      <td>0.47772</td>
      <td>0.77975</td>
      <td>0.25964</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.47566</td>
      <td>0.36829</td>
      <td>-0.20248</td>
      <td>0.46521</td>
      <td>0.36961</td>
      <td>0.13703</td>
      <td>0.43541</td>
      <td>0.40919</td>
      <td>-0.22920</td>
      <td>0.43717</td>
      <td>...</td>
      <td>-0.13218</td>
      <td>0.44012</td>
      <td>0.70978</td>
      <td>-0.13218</td>
      <td>0.49025</td>
      <td>0.80250</td>
      <td>0.04281</td>
      <td>0.47729</td>
      <td>0.78667</td>
      <td>0.26961</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.47564</td>
      <td>0.37430</td>
      <td>-0.18938</td>
      <td>0.46207</td>
      <td>0.37549</td>
      <td>0.14621</td>
      <td>0.43440</td>
      <td>0.41007</td>
      <td>-0.17177</td>
      <td>0.42148</td>
      <td>...</td>
      <td>-0.15338</td>
      <td>0.43990</td>
      <td>0.71165</td>
      <td>-0.15338</td>
      <td>0.49025</td>
      <td>0.79914</td>
      <td>0.01392</td>
      <td>0.47770</td>
      <td>0.79031</td>
      <td>0.24481</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.47562</td>
      <td>0.37575</td>
      <td>-0.18594</td>
      <td>0.46057</td>
      <td>0.37762</td>
      <td>0.14759</td>
      <td>0.43464</td>
      <td>0.40998</td>
      <td>-0.16453</td>
      <td>0.42115</td>
      <td>...</td>
      <td>-0.15670</td>
      <td>0.43986</td>
      <td>0.71251</td>
      <td>-0.15670</td>
      <td>0.49012</td>
      <td>0.79593</td>
      <td>0.00993</td>
      <td>0.47781</td>
      <td>0.79070</td>
      <td>0.23239</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.47550</td>
      <td>0.38025</td>
      <td>-0.16920</td>
      <td>0.45676</td>
      <td>0.38133</td>
      <td>0.15364</td>
      <td>0.43611</td>
      <td>0.40279</td>
      <td>-0.15287</td>
      <td>0.41423</td>
      <td>...</td>
      <td>-0.18181</td>
      <td>0.43991</td>
      <td>0.71509</td>
      <td>-0.18181</td>
      <td>0.48992</td>
      <td>0.79205</td>
      <td>0.00800</td>
      <td>0.47661</td>
      <td>0.79046</td>
      <td>0.20668</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>322</th>
      <td>0.48019</td>
      <td>0.32821</td>
      <td>-0.20308</td>
      <td>0.47451</td>
      <td>0.32595</td>
      <td>0.13444</td>
      <td>0.43550</td>
      <td>0.40184</td>
      <td>-0.16291</td>
      <td>0.43974</td>
      <td>...</td>
      <td>-0.06003</td>
      <td>0.46350</td>
      <td>0.66583</td>
      <td>-0.06003</td>
      <td>0.48441</td>
      <td>0.79781</td>
      <td>-0.01616</td>
      <td>0.47730</td>
      <td>0.75671</td>
      <td>0.32375</td>
    </tr>
    <tr>
      <th>323</th>
      <td>0.48018</td>
      <td>0.32822</td>
      <td>-0.20315</td>
      <td>0.47450</td>
      <td>0.32612</td>
      <td>0.13453</td>
      <td>0.43524</td>
      <td>0.40189</td>
      <td>-0.16263</td>
      <td>0.43977</td>
      <td>...</td>
      <td>-0.06013</td>
      <td>0.46345</td>
      <td>0.66577</td>
      <td>-0.06013</td>
      <td>0.48436</td>
      <td>0.79771</td>
      <td>-0.01214</td>
      <td>0.47731</td>
      <td>0.75673</td>
      <td>0.32395</td>
    </tr>
    <tr>
      <th>324</th>
      <td>0.48000</td>
      <td>0.32832</td>
      <td>-0.20425</td>
      <td>0.47436</td>
      <td>0.32628</td>
      <td>0.12783</td>
      <td>0.43484</td>
      <td>0.40181</td>
      <td>-0.16134</td>
      <td>0.43978</td>
      <td>...</td>
      <td>-0.06047</td>
      <td>0.46704</td>
      <td>0.66632</td>
      <td>-0.06047</td>
      <td>0.48453</td>
      <td>0.79771</td>
      <td>-0.01742</td>
      <td>0.47731</td>
      <td>0.75644</td>
      <td>0.32416</td>
    </tr>
    <tr>
      <th>325</th>
      <td>0.47996</td>
      <td>0.32852</td>
      <td>-0.20747</td>
      <td>0.47425</td>
      <td>0.32644</td>
      <td>0.12303</td>
      <td>0.43439</td>
      <td>0.40183</td>
      <td>-0.16087</td>
      <td>0.43983</td>
      <td>...</td>
      <td>-0.06090</td>
      <td>0.46859</td>
      <td>0.66701</td>
      <td>-0.06090</td>
      <td>0.48463</td>
      <td>0.79772</td>
      <td>-0.01855</td>
      <td>0.47714</td>
      <td>0.75570</td>
      <td>0.34171</td>
    </tr>
    <tr>
      <th>326</th>
      <td>0.47921</td>
      <td>0.32966</td>
      <td>-0.20799</td>
      <td>0.47427</td>
      <td>0.32708</td>
      <td>0.12438</td>
      <td>0.43409</td>
      <td>0.40355</td>
      <td>-0.16337</td>
      <td>0.43958</td>
      <td>...</td>
      <td>-0.06316</td>
      <td>0.46835</td>
      <td>0.66702</td>
      <td>-0.06316</td>
      <td>0.48463</td>
      <td>0.79804</td>
      <td>-0.02878</td>
      <td>0.47701</td>
      <td>0.75562</td>
      <td>0.34105</td>
    </tr>
  </tbody>
</table>
<p>327 rows × 36 columns</p>
</div>




```python
sqaut_bad_45_1 = pd.read_csv('datacsv\\sqaut_bad_45_1.csv')
sqaut_bad_45_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.48937</td>
      <td>0.33414</td>
      <td>-0.10574</td>
      <td>0.43311</td>
      <td>0.33589</td>
      <td>0.10272</td>
      <td>0.44921</td>
      <td>0.40206</td>
      <td>-0.08089</td>
      <td>0.40929</td>
      <td>...</td>
      <td>-0.07111</td>
      <td>0.47338</td>
      <td>0.66452</td>
      <td>-0.07111</td>
      <td>0.49492</td>
      <td>0.78911</td>
      <td>0.00894</td>
      <td>0.43307</td>
      <td>0.76279</td>
      <td>0.21414</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.48953</td>
      <td>0.33306</td>
      <td>-0.12440</td>
      <td>0.43250</td>
      <td>0.33563</td>
      <td>0.10012</td>
      <td>0.45011</td>
      <td>0.40562</td>
      <td>-0.07663</td>
      <td>0.40788</td>
      <td>...</td>
      <td>-0.06783</td>
      <td>0.47394</td>
      <td>0.66595</td>
      <td>-0.06783</td>
      <td>0.49706</td>
      <td>0.79254</td>
      <td>0.01446</td>
      <td>0.43223</td>
      <td>0.76125</td>
      <td>0.29506</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.48946</td>
      <td>0.33167</td>
      <td>-0.12900</td>
      <td>0.43242</td>
      <td>0.33522</td>
      <td>0.10009</td>
      <td>0.44915</td>
      <td>0.40546</td>
      <td>-0.07577</td>
      <td>0.40661</td>
      <td>...</td>
      <td>-0.06726</td>
      <td>0.47387</td>
      <td>0.66596</td>
      <td>-0.06726</td>
      <td>0.49761</td>
      <td>0.79333</td>
      <td>0.01421</td>
      <td>0.43140</td>
      <td>0.76065</td>
      <td>0.28204</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.48945</td>
      <td>0.33108</td>
      <td>-0.12980</td>
      <td>0.43236</td>
      <td>0.33490</td>
      <td>0.10010</td>
      <td>0.44845</td>
      <td>0.40537</td>
      <td>-0.07566</td>
      <td>0.40585</td>
      <td>...</td>
      <td>-0.06650</td>
      <td>0.47383</td>
      <td>0.66597</td>
      <td>-0.06650</td>
      <td>0.49784</td>
      <td>0.79370</td>
      <td>0.01393</td>
      <td>0.43091</td>
      <td>0.76040</td>
      <td>0.28147</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.48909</td>
      <td>0.33028</td>
      <td>-0.12879</td>
      <td>0.43228</td>
      <td>0.33479</td>
      <td>0.10046</td>
      <td>0.44735</td>
      <td>0.40410</td>
      <td>-0.07610</td>
      <td>0.40515</td>
      <td>...</td>
      <td>-0.06416</td>
      <td>0.47382</td>
      <td>0.66596</td>
      <td>-0.06416</td>
      <td>0.49783</td>
      <td>0.79359</td>
      <td>0.02081</td>
      <td>0.43056</td>
      <td>0.76066</td>
      <td>0.27063</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>326</th>
      <td>0.49793</td>
      <td>0.32689</td>
      <td>-0.09683</td>
      <td>0.43285</td>
      <td>0.32777</td>
      <td>0.08111</td>
      <td>0.45540</td>
      <td>0.38098</td>
      <td>-0.07690</td>
      <td>0.40695</td>
      <td>...</td>
      <td>-0.07700</td>
      <td>0.48354</td>
      <td>0.65624</td>
      <td>-0.07700</td>
      <td>0.50226</td>
      <td>0.79064</td>
      <td>-0.02826</td>
      <td>0.43443</td>
      <td>0.75605</td>
      <td>0.25068</td>
    </tr>
    <tr>
      <th>327</th>
      <td>0.49779</td>
      <td>0.32702</td>
      <td>-0.08863</td>
      <td>0.43282</td>
      <td>0.32718</td>
      <td>0.08215</td>
      <td>0.45597</td>
      <td>0.38036</td>
      <td>-0.06240</td>
      <td>0.40695</td>
      <td>...</td>
      <td>-0.07661</td>
      <td>0.48223</td>
      <td>0.65436</td>
      <td>-0.07661</td>
      <td>0.50218</td>
      <td>0.79031</td>
      <td>-0.02311</td>
      <td>0.43445</td>
      <td>0.75575</td>
      <td>0.24681</td>
    </tr>
    <tr>
      <th>328</th>
      <td>0.49765</td>
      <td>0.32710</td>
      <td>-0.08660</td>
      <td>0.43279</td>
      <td>0.32667</td>
      <td>0.08254</td>
      <td>0.45745</td>
      <td>0.38072</td>
      <td>-0.05628</td>
      <td>0.40696</td>
      <td>...</td>
      <td>-0.08370</td>
      <td>0.48177</td>
      <td>0.65394</td>
      <td>-0.08370</td>
      <td>0.50223</td>
      <td>0.79030</td>
      <td>-0.03740</td>
      <td>0.43450</td>
      <td>0.75552</td>
      <td>0.24967</td>
    </tr>
    <tr>
      <th>329</th>
      <td>0.49732</td>
      <td>0.32716</td>
      <td>-0.08801</td>
      <td>0.43277</td>
      <td>0.32662</td>
      <td>0.08196</td>
      <td>0.45645</td>
      <td>0.38080</td>
      <td>-0.05781</td>
      <td>0.40696</td>
      <td>...</td>
      <td>-0.08165</td>
      <td>0.48177</td>
      <td>0.65399</td>
      <td>-0.08165</td>
      <td>0.50258</td>
      <td>0.79034</td>
      <td>-0.03190</td>
      <td>0.43478</td>
      <td>0.75544</td>
      <td>0.25040</td>
    </tr>
    <tr>
      <th>330</th>
      <td>0.49685</td>
      <td>0.32722</td>
      <td>-0.09520</td>
      <td>0.43278</td>
      <td>0.32667</td>
      <td>0.07936</td>
      <td>0.45628</td>
      <td>0.38136</td>
      <td>-0.05941</td>
      <td>0.40700</td>
      <td>...</td>
      <td>-0.08144</td>
      <td>0.48185</td>
      <td>0.65456</td>
      <td>-0.08144</td>
      <td>0.50287</td>
      <td>0.79038</td>
      <td>-0.02727</td>
      <td>0.43484</td>
      <td>0.75542</td>
      <td>0.25737</td>
    </tr>
  </tbody>
</table>
<p>331 rows × 36 columns</p>
</div>




```python
sqaut_bad_60_1 = pd.read_csv('datacsv\\sqaut_bad_60_1.csv')
sqaut_bad_60_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50524</td>
      <td>0.32539</td>
      <td>-0.09097</td>
      <td>0.43310</td>
      <td>0.31901</td>
      <td>0.05912</td>
      <td>0.48247</td>
      <td>0.41009</td>
      <td>-0.07526</td>
      <td>0.40917</td>
      <td>...</td>
      <td>-0.03633</td>
      <td>0.49124</td>
      <td>0.66604</td>
      <td>-0.03633</td>
      <td>0.51091</td>
      <td>0.79386</td>
      <td>0.06508</td>
      <td>0.42780</td>
      <td>0.76303</td>
      <td>0.24091</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50534</td>
      <td>0.32538</td>
      <td>-0.09230</td>
      <td>0.43289</td>
      <td>0.32077</td>
      <td>0.07533</td>
      <td>0.48078</td>
      <td>0.40450</td>
      <td>-0.09017</td>
      <td>0.40899</td>
      <td>...</td>
      <td>-0.03881</td>
      <td>0.49127</td>
      <td>0.66883</td>
      <td>-0.03881</td>
      <td>0.51309</td>
      <td>0.79609</td>
      <td>0.06493</td>
      <td>0.42782</td>
      <td>0.76311</td>
      <td>0.28096</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50540</td>
      <td>0.32536</td>
      <td>-0.09189</td>
      <td>0.43242</td>
      <td>0.32199</td>
      <td>0.07951</td>
      <td>0.48048</td>
      <td>0.40266</td>
      <td>-0.09030</td>
      <td>0.40889</td>
      <td>...</td>
      <td>-0.03877</td>
      <td>0.49131</td>
      <td>0.67066</td>
      <td>-0.03877</td>
      <td>0.51406</td>
      <td>0.79692</td>
      <td>0.07062</td>
      <td>0.42782</td>
      <td>0.76353</td>
      <td>0.27450</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50545</td>
      <td>0.32532</td>
      <td>-0.09006</td>
      <td>0.43198</td>
      <td>0.32272</td>
      <td>0.08126</td>
      <td>0.48032</td>
      <td>0.40141</td>
      <td>-0.08967</td>
      <td>0.40881</td>
      <td>...</td>
      <td>-0.03931</td>
      <td>0.49131</td>
      <td>0.67165</td>
      <td>-0.03931</td>
      <td>0.51444</td>
      <td>0.79718</td>
      <td>0.06958</td>
      <td>0.42784</td>
      <td>0.76390</td>
      <td>0.27292</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50549</td>
      <td>0.32536</td>
      <td>-0.08828</td>
      <td>0.43168</td>
      <td>0.32326</td>
      <td>0.08176</td>
      <td>0.47932</td>
      <td>0.40095</td>
      <td>-0.08867</td>
      <td>0.40857</td>
      <td>...</td>
      <td>-0.03948</td>
      <td>0.49123</td>
      <td>0.67214</td>
      <td>-0.03948</td>
      <td>0.51441</td>
      <td>0.79714</td>
      <td>0.06846</td>
      <td>0.42785</td>
      <td>0.76476</td>
      <td>0.26760</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>333</th>
      <td>0.50202</td>
      <td>0.32328</td>
      <td>-0.08729</td>
      <td>0.42903</td>
      <td>0.32081</td>
      <td>0.06856</td>
      <td>0.47712</td>
      <td>0.39830</td>
      <td>-0.09151</td>
      <td>0.40528</td>
      <td>...</td>
      <td>-0.05112</td>
      <td>0.49271</td>
      <td>0.66112</td>
      <td>-0.05112</td>
      <td>0.51454</td>
      <td>0.79753</td>
      <td>0.04260</td>
      <td>0.42581</td>
      <td>0.76098</td>
      <td>0.28549</td>
    </tr>
    <tr>
      <th>334</th>
      <td>0.50165</td>
      <td>0.32217</td>
      <td>-0.08495</td>
      <td>0.42881</td>
      <td>0.31953</td>
      <td>0.06748</td>
      <td>0.47482</td>
      <td>0.39158</td>
      <td>-0.09984</td>
      <td>0.40508</td>
      <td>...</td>
      <td>-0.05323</td>
      <td>0.49256</td>
      <td>0.66051</td>
      <td>-0.05323</td>
      <td>0.51444</td>
      <td>0.79758</td>
      <td>0.03427</td>
      <td>0.42575</td>
      <td>0.76099</td>
      <td>0.28713</td>
    </tr>
    <tr>
      <th>335</th>
      <td>0.50168</td>
      <td>0.32114</td>
      <td>-0.07981</td>
      <td>0.42874</td>
      <td>0.31883</td>
      <td>0.06894</td>
      <td>0.47461</td>
      <td>0.38707</td>
      <td>-0.10588</td>
      <td>0.40504</td>
      <td>...</td>
      <td>-0.05562</td>
      <td>0.49256</td>
      <td>0.65955</td>
      <td>-0.05562</td>
      <td>0.51447</td>
      <td>0.79744</td>
      <td>0.02979</td>
      <td>0.42573</td>
      <td>0.76099</td>
      <td>0.28357</td>
    </tr>
    <tr>
      <th>336</th>
      <td>0.50180</td>
      <td>0.32098</td>
      <td>-0.08920</td>
      <td>0.42925</td>
      <td>0.31874</td>
      <td>0.06883</td>
      <td>0.47458</td>
      <td>0.38751</td>
      <td>-0.10140</td>
      <td>0.40531</td>
      <td>...</td>
      <td>-0.05181</td>
      <td>0.49257</td>
      <td>0.65961</td>
      <td>-0.05181</td>
      <td>0.51449</td>
      <td>0.79742</td>
      <td>0.04359</td>
      <td>0.42568</td>
      <td>0.76149</td>
      <td>0.28360</td>
    </tr>
    <tr>
      <th>337</th>
      <td>0.50179</td>
      <td>0.32063</td>
      <td>-0.09146</td>
      <td>0.42922</td>
      <td>0.31882</td>
      <td>0.06995</td>
      <td>0.47342</td>
      <td>0.38747</td>
      <td>-0.10992</td>
      <td>0.40535</td>
      <td>...</td>
      <td>-0.05035</td>
      <td>0.49257</td>
      <td>0.66007</td>
      <td>-0.05035</td>
      <td>0.51449</td>
      <td>0.79746</td>
      <td>0.04340</td>
      <td>0.42560</td>
      <td>0.76188</td>
      <td>0.28323</td>
    </tr>
  </tbody>
</table>
<p>338 rows × 36 columns</p>
</div>




```python
sqaut_bad_90_1 = pd.read_csv('datacsv\\sqaut_bad_90_1.csv')
sqaut_bad_90_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.58119</td>
      <td>0.33245</td>
      <td>-0.03325</td>
      <td>0.49332</td>
      <td>0.33177</td>
      <td>-0.00753</td>
      <td>0.58277</td>
      <td>0.41620</td>
      <td>-0.12242</td>
      <td>0.48628</td>
      <td>...</td>
      <td>0.05532</td>
      <td>0.58768</td>
      <td>0.67544</td>
      <td>0.05532</td>
      <td>0.59941</td>
      <td>0.78354</td>
      <td>0.26059</td>
      <td>0.48503</td>
      <td>0.79463</td>
      <td>0.19434</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.58125</td>
      <td>0.33316</td>
      <td>-0.05236</td>
      <td>0.49307</td>
      <td>0.33202</td>
      <td>-0.03848</td>
      <td>0.58188</td>
      <td>0.41742</td>
      <td>-0.16946</td>
      <td>0.48628</td>
      <td>...</td>
      <td>0.04818</td>
      <td>0.58849</td>
      <td>0.67704</td>
      <td>0.04818</td>
      <td>0.59938</td>
      <td>0.78398</td>
      <td>0.27133</td>
      <td>0.48362</td>
      <td>0.79447</td>
      <td>0.19937</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.58143</td>
      <td>0.33576</td>
      <td>-0.04984</td>
      <td>0.49216</td>
      <td>0.33361</td>
      <td>-0.03594</td>
      <td>0.58051</td>
      <td>0.42239</td>
      <td>-0.16386</td>
      <td>0.48628</td>
      <td>...</td>
      <td>0.02505</td>
      <td>0.59002</td>
      <td>0.68332</td>
      <td>0.02505</td>
      <td>0.59937</td>
      <td>0.78501</td>
      <td>0.27301</td>
      <td>0.48358</td>
      <td>0.79408</td>
      <td>0.21248</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.58150</td>
      <td>0.33757</td>
      <td>-0.04844</td>
      <td>0.49171</td>
      <td>0.33459</td>
      <td>-0.03806</td>
      <td>0.58006</td>
      <td>0.42379</td>
      <td>-0.16303</td>
      <td>0.48628</td>
      <td>...</td>
      <td>0.02542</td>
      <td>0.59091</td>
      <td>0.68611</td>
      <td>0.02542</td>
      <td>0.59938</td>
      <td>0.78565</td>
      <td>0.27207</td>
      <td>0.48357</td>
      <td>0.79364</td>
      <td>0.21148</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.58163</td>
      <td>0.34268</td>
      <td>-0.05124</td>
      <td>0.49121</td>
      <td>0.33936</td>
      <td>-0.03926</td>
      <td>0.57953</td>
      <td>0.42824</td>
      <td>-0.16606</td>
      <td>0.48642</td>
      <td>...</td>
      <td>0.02742</td>
      <td>0.59238</td>
      <td>0.68781</td>
      <td>0.02742</td>
      <td>0.59940</td>
      <td>0.78590</td>
      <td>0.28637</td>
      <td>0.48359</td>
      <td>0.79318</td>
      <td>0.21985</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>341</th>
      <td>0.58490</td>
      <td>0.33322</td>
      <td>-0.09797</td>
      <td>0.49046</td>
      <td>0.32844</td>
      <td>-0.11618</td>
      <td>0.60150</td>
      <td>0.43195</td>
      <td>-0.02528</td>
      <td>0.47557</td>
      <td>...</td>
      <td>0.02460</td>
      <td>0.57945</td>
      <td>0.66794</td>
      <td>0.02460</td>
      <td>0.59775</td>
      <td>0.78549</td>
      <td>0.20197</td>
      <td>0.48907</td>
      <td>0.78584</td>
      <td>0.18848</td>
    </tr>
    <tr>
      <th>342</th>
      <td>0.58503</td>
      <td>0.33265</td>
      <td>-0.10111</td>
      <td>0.49048</td>
      <td>0.32770</td>
      <td>-0.11524</td>
      <td>0.60128</td>
      <td>0.43072</td>
      <td>-0.02984</td>
      <td>0.47690</td>
      <td>...</td>
      <td>0.04409</td>
      <td>0.57942</td>
      <td>0.66414</td>
      <td>0.04409</td>
      <td>0.59776</td>
      <td>0.78302</td>
      <td>0.20027</td>
      <td>0.49031</td>
      <td>0.78196</td>
      <td>0.18577</td>
    </tr>
    <tr>
      <th>343</th>
      <td>0.58525</td>
      <td>0.33244</td>
      <td>-0.10349</td>
      <td>0.49049</td>
      <td>0.32721</td>
      <td>-0.11261</td>
      <td>0.60119</td>
      <td>0.43031</td>
      <td>-0.03148</td>
      <td>0.47759</td>
      <td>...</td>
      <td>0.04479</td>
      <td>0.57920</td>
      <td>0.66281</td>
      <td>0.04479</td>
      <td>0.59761</td>
      <td>0.78252</td>
      <td>0.19678</td>
      <td>0.49109</td>
      <td>0.78029</td>
      <td>0.18699</td>
    </tr>
    <tr>
      <th>344</th>
      <td>0.58526</td>
      <td>0.33248</td>
      <td>-0.10342</td>
      <td>0.49042</td>
      <td>0.32722</td>
      <td>-0.10916</td>
      <td>0.60077</td>
      <td>0.43034</td>
      <td>-0.03310</td>
      <td>0.47804</td>
      <td>...</td>
      <td>0.04078</td>
      <td>0.57896</td>
      <td>0.66309</td>
      <td>0.04078</td>
      <td>0.59780</td>
      <td>0.78261</td>
      <td>0.19764</td>
      <td>0.49106</td>
      <td>0.78131</td>
      <td>0.19194</td>
    </tr>
    <tr>
      <th>345</th>
      <td>0.58527</td>
      <td>0.33219</td>
      <td>-0.10376</td>
      <td>0.49041</td>
      <td>0.32708</td>
      <td>-0.10911</td>
      <td>0.60051</td>
      <td>0.43027</td>
      <td>-0.03383</td>
      <td>0.47840</td>
      <td>...</td>
      <td>0.04456</td>
      <td>0.57888</td>
      <td>0.66293</td>
      <td>0.04456</td>
      <td>0.59766</td>
      <td>0.78252</td>
      <td>0.20072</td>
      <td>0.49158</td>
      <td>0.78076</td>
      <td>0.19118</td>
    </tr>
  </tbody>
</table>
<p>346 rows × 36 columns</p>
</div>




```python
sqaut_bad_105_1 = pd.read_csv('datacsv\\sqaut_bad_105_1.csv')
sqaut_bad_105_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.57256</td>
      <td>0.32584</td>
      <td>0.04389</td>
      <td>0.49271</td>
      <td>0.32736</td>
      <td>-0.08826</td>
      <td>0.59561</td>
      <td>0.40988</td>
      <td>-0.06909</td>
      <td>0.51360</td>
      <td>...</td>
      <td>0.13590</td>
      <td>0.57147</td>
      <td>0.65476</td>
      <td>0.13590</td>
      <td>0.57213</td>
      <td>0.76472</td>
      <td>0.33463</td>
      <td>0.49155</td>
      <td>0.79011</td>
      <td>0.17874</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.57212</td>
      <td>0.32589</td>
      <td>0.05810</td>
      <td>0.49271</td>
      <td>0.32727</td>
      <td>-0.07987</td>
      <td>0.59560</td>
      <td>0.41069</td>
      <td>-0.05750</td>
      <td>0.51017</td>
      <td>...</td>
      <td>0.13105</td>
      <td>0.57106</td>
      <td>0.65058</td>
      <td>0.13105</td>
      <td>0.57214</td>
      <td>0.76368</td>
      <td>0.33469</td>
      <td>0.49172</td>
      <td>0.79057</td>
      <td>0.13897</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.57186</td>
      <td>0.32593</td>
      <td>0.06541</td>
      <td>0.49273</td>
      <td>0.32718</td>
      <td>-0.07831</td>
      <td>0.59568</td>
      <td>0.41091</td>
      <td>-0.05016</td>
      <td>0.50924</td>
      <td>...</td>
      <td>0.13125</td>
      <td>0.57087</td>
      <td>0.64906</td>
      <td>0.13125</td>
      <td>0.57218</td>
      <td>0.76326</td>
      <td>0.33610</td>
      <td>0.49172</td>
      <td>0.79119</td>
      <td>0.12909</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.57168</td>
      <td>0.32595</td>
      <td>0.06556</td>
      <td>0.49275</td>
      <td>0.32709</td>
      <td>-0.07893</td>
      <td>0.59577</td>
      <td>0.41103</td>
      <td>-0.04991</td>
      <td>0.50890</td>
      <td>...</td>
      <td>0.13158</td>
      <td>0.57080</td>
      <td>0.64836</td>
      <td>0.13158</td>
      <td>0.57222</td>
      <td>0.76299</td>
      <td>0.34132</td>
      <td>0.49172</td>
      <td>0.79170</td>
      <td>0.13080</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.57168</td>
      <td>0.32605</td>
      <td>0.06914</td>
      <td>0.49280</td>
      <td>0.32696</td>
      <td>-0.07666</td>
      <td>0.59596</td>
      <td>0.41125</td>
      <td>-0.04550</td>
      <td>0.50880</td>
      <td>...</td>
      <td>0.13179</td>
      <td>0.57077</td>
      <td>0.64804</td>
      <td>0.13179</td>
      <td>0.57243</td>
      <td>0.76289</td>
      <td>0.34156</td>
      <td>0.49170</td>
      <td>0.79229</td>
      <td>0.12940</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>333</th>
      <td>0.57393</td>
      <td>0.32548</td>
      <td>0.06137</td>
      <td>0.49647</td>
      <td>0.32415</td>
      <td>-0.09265</td>
      <td>0.60057</td>
      <td>0.40466</td>
      <td>-0.06326</td>
      <td>0.51895</td>
      <td>...</td>
      <td>0.16529</td>
      <td>0.56811</td>
      <td>0.64751</td>
      <td>0.16529</td>
      <td>0.57537</td>
      <td>0.75974</td>
      <td>0.35832</td>
      <td>0.48840</td>
      <td>0.79224</td>
      <td>0.12309</td>
    </tr>
    <tr>
      <th>334</th>
      <td>0.57383</td>
      <td>0.32512</td>
      <td>0.06386</td>
      <td>0.49677</td>
      <td>0.32341</td>
      <td>-0.09830</td>
      <td>0.60057</td>
      <td>0.40446</td>
      <td>-0.05956</td>
      <td>0.51982</td>
      <td>...</td>
      <td>0.16316</td>
      <td>0.56813</td>
      <td>0.64713</td>
      <td>0.16316</td>
      <td>0.57538</td>
      <td>0.75908</td>
      <td>0.35346</td>
      <td>0.48868</td>
      <td>0.79156</td>
      <td>0.12781</td>
    </tr>
    <tr>
      <th>335</th>
      <td>0.57378</td>
      <td>0.32467</td>
      <td>0.06355</td>
      <td>0.49689</td>
      <td>0.32293</td>
      <td>-0.10357</td>
      <td>0.60052</td>
      <td>0.40371</td>
      <td>-0.06064</td>
      <td>0.52107</td>
      <td>...</td>
      <td>0.16405</td>
      <td>0.56814</td>
      <td>0.64643</td>
      <td>0.16405</td>
      <td>0.57535</td>
      <td>0.75786</td>
      <td>0.35331</td>
      <td>0.48886</td>
      <td>0.79155</td>
      <td>0.12651</td>
    </tr>
    <tr>
      <th>336</th>
      <td>0.57353</td>
      <td>0.32467</td>
      <td>0.06243</td>
      <td>0.49645</td>
      <td>0.32292</td>
      <td>-0.10268</td>
      <td>0.60053</td>
      <td>0.40383</td>
      <td>-0.06494</td>
      <td>0.52004</td>
      <td>...</td>
      <td>0.16305</td>
      <td>0.56778</td>
      <td>0.64789</td>
      <td>0.16305</td>
      <td>0.57491</td>
      <td>0.75814</td>
      <td>0.35679</td>
      <td>0.48883</td>
      <td>0.79251</td>
      <td>0.11115</td>
    </tr>
    <tr>
      <th>337</th>
      <td>0.57342</td>
      <td>0.32460</td>
      <td>0.06027</td>
      <td>0.49620</td>
      <td>0.32275</td>
      <td>-0.09995</td>
      <td>0.60059</td>
      <td>0.40393</td>
      <td>-0.06737</td>
      <td>0.52002</td>
      <td>...</td>
      <td>0.16200</td>
      <td>0.56763</td>
      <td>0.64882</td>
      <td>0.16200</td>
      <td>0.57460</td>
      <td>0.75817</td>
      <td>0.35958</td>
      <td>0.48880</td>
      <td>0.79264</td>
      <td>0.11159</td>
    </tr>
  </tbody>
</table>
<p>338 rows × 36 columns</p>
</div>




```python
sqaut_bad_135_1 = pd.read_csv('datacsv\\sqaut_bad_135_1.csv')
sqaut_bad_135_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.56968</td>
      <td>0.33789</td>
      <td>0.08011</td>
      <td>0.51026</td>
      <td>0.32695</td>
      <td>-0.13644</td>
      <td>0.60037</td>
      <td>0.41344</td>
      <td>-0.04329</td>
      <td>0.53880</td>
      <td>...</td>
      <td>0.17349</td>
      <td>0.57431</td>
      <td>0.65140</td>
      <td>0.17349</td>
      <td>0.56732</td>
      <td>0.75608</td>
      <td>0.35495</td>
      <td>0.50179</td>
      <td>0.79109</td>
      <td>0.08288</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.56968</td>
      <td>0.33858</td>
      <td>0.07206</td>
      <td>0.51030</td>
      <td>0.32841</td>
      <td>-0.16270</td>
      <td>0.60028</td>
      <td>0.41332</td>
      <td>-0.05941</td>
      <td>0.53951</td>
      <td>...</td>
      <td>0.20556</td>
      <td>0.57334</td>
      <td>0.65227</td>
      <td>0.20556</td>
      <td>0.56686</td>
      <td>0.75689</td>
      <td>0.38254</td>
      <td>0.50160</td>
      <td>0.79136</td>
      <td>0.08412</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.56975</td>
      <td>0.33896</td>
      <td>0.07304</td>
      <td>0.51052</td>
      <td>0.32930</td>
      <td>-0.16742</td>
      <td>0.60054</td>
      <td>0.41324</td>
      <td>-0.05752</td>
      <td>0.54111</td>
      <td>...</td>
      <td>0.21458</td>
      <td>0.57320</td>
      <td>0.65386</td>
      <td>0.21458</td>
      <td>0.56674</td>
      <td>0.75731</td>
      <td>0.39816</td>
      <td>0.50149</td>
      <td>0.79138</td>
      <td>0.10027</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.56976</td>
      <td>0.33896</td>
      <td>0.07818</td>
      <td>0.51092</td>
      <td>0.32971</td>
      <td>-0.16558</td>
      <td>0.60071</td>
      <td>0.41319</td>
      <td>-0.05588</td>
      <td>0.54169</td>
      <td>...</td>
      <td>0.21709</td>
      <td>0.57316</td>
      <td>0.65509</td>
      <td>0.21709</td>
      <td>0.56662</td>
      <td>0.75770</td>
      <td>0.40125</td>
      <td>0.50149</td>
      <td>0.79134</td>
      <td>0.10026</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.57029</td>
      <td>0.33875</td>
      <td>0.07906</td>
      <td>0.51128</td>
      <td>0.32977</td>
      <td>-0.16713</td>
      <td>0.60179</td>
      <td>0.41312</td>
      <td>-0.05580</td>
      <td>0.54166</td>
      <td>...</td>
      <td>0.21958</td>
      <td>0.57316</td>
      <td>0.65518</td>
      <td>0.21958</td>
      <td>0.56684</td>
      <td>0.75769</td>
      <td>0.40528</td>
      <td>0.50163</td>
      <td>0.79133</td>
      <td>0.08448</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>326</th>
      <td>0.56970</td>
      <td>0.33554</td>
      <td>0.05984</td>
      <td>0.50291</td>
      <td>0.32748</td>
      <td>-0.15664</td>
      <td>0.59839</td>
      <td>0.40859</td>
      <td>-0.06510</td>
      <td>0.53425</td>
      <td>...</td>
      <td>0.19067</td>
      <td>0.56643</td>
      <td>0.64422</td>
      <td>0.19067</td>
      <td>0.56419</td>
      <td>0.75188</td>
      <td>0.35665</td>
      <td>0.49855</td>
      <td>0.78865</td>
      <td>0.09234</td>
    </tr>
    <tr>
      <th>327</th>
      <td>0.56972</td>
      <td>0.33568</td>
      <td>0.06316</td>
      <td>0.50296</td>
      <td>0.32752</td>
      <td>-0.15634</td>
      <td>0.59880</td>
      <td>0.40813</td>
      <td>-0.06450</td>
      <td>0.53408</td>
      <td>...</td>
      <td>0.19898</td>
      <td>0.56679</td>
      <td>0.64492</td>
      <td>0.19898</td>
      <td>0.56422</td>
      <td>0.75199</td>
      <td>0.36450</td>
      <td>0.49849</td>
      <td>0.78865</td>
      <td>0.07990</td>
    </tr>
    <tr>
      <th>328</th>
      <td>0.56974</td>
      <td>0.33599</td>
      <td>0.06421</td>
      <td>0.50299</td>
      <td>0.32758</td>
      <td>-0.15726</td>
      <td>0.59886</td>
      <td>0.40800</td>
      <td>-0.06480</td>
      <td>0.53420</td>
      <td>...</td>
      <td>0.19967</td>
      <td>0.56692</td>
      <td>0.64584</td>
      <td>0.19967</td>
      <td>0.56423</td>
      <td>0.75212</td>
      <td>0.37113</td>
      <td>0.49833</td>
      <td>0.78867</td>
      <td>0.08005</td>
    </tr>
    <tr>
      <th>329</th>
      <td>0.56976</td>
      <td>0.33663</td>
      <td>0.06402</td>
      <td>0.50303</td>
      <td>0.32761</td>
      <td>-0.15937</td>
      <td>0.59938</td>
      <td>0.40799</td>
      <td>-0.06771</td>
      <td>0.53470</td>
      <td>...</td>
      <td>0.20554</td>
      <td>0.56721</td>
      <td>0.64627</td>
      <td>0.20554</td>
      <td>0.56424</td>
      <td>0.75218</td>
      <td>0.37702</td>
      <td>0.49827</td>
      <td>0.78908</td>
      <td>0.07394</td>
    </tr>
    <tr>
      <th>330</th>
      <td>0.56977</td>
      <td>0.33713</td>
      <td>0.06142</td>
      <td>0.50297</td>
      <td>0.32762</td>
      <td>-0.15867</td>
      <td>0.59943</td>
      <td>0.40805</td>
      <td>-0.07148</td>
      <td>0.53459</td>
      <td>...</td>
      <td>0.20787</td>
      <td>0.56748</td>
      <td>0.64669</td>
      <td>0.20787</td>
      <td>0.56438</td>
      <td>0.75226</td>
      <td>0.37775</td>
      <td>0.49827</td>
      <td>0.79051</td>
      <td>0.07252</td>
    </tr>
  </tbody>
</table>
<p>331 rows × 36 columns</p>
</div>




```python
sqaut_bad_155_1 = pd.read_csv('datacsv\\sqaut_bad_155_1.csv')
sqaut_bad_155_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53546</td>
      <td>0.36441</td>
      <td>0.13089</td>
      <td>0.53757</td>
      <td>0.36771</td>
      <td>-0.17152</td>
      <td>0.56928</td>
      <td>0.43159</td>
      <td>0.05345</td>
      <td>0.58585</td>
      <td>...</td>
      <td>0.12504</td>
      <td>0.56528</td>
      <td>0.66994</td>
      <td>0.12504</td>
      <td>0.51942</td>
      <td>0.78261</td>
      <td>0.17197</td>
      <td>0.51061</td>
      <td>0.80993</td>
      <td>-0.01082</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53586</td>
      <td>0.37145</td>
      <td>0.13073</td>
      <td>0.53561</td>
      <td>0.36792</td>
      <td>-0.19388</td>
      <td>0.56945</td>
      <td>0.43162</td>
      <td>0.12774</td>
      <td>0.57702</td>
      <td>...</td>
      <td>0.14824</td>
      <td>0.57214</td>
      <td>0.67025</td>
      <td>0.14824</td>
      <td>0.52508</td>
      <td>0.77950</td>
      <td>0.22527</td>
      <td>0.51157</td>
      <td>0.80567</td>
      <td>0.05621</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53615</td>
      <td>0.37626</td>
      <td>0.13021</td>
      <td>0.53564</td>
      <td>0.37566</td>
      <td>-0.19846</td>
      <td>0.57147</td>
      <td>0.43295</td>
      <td>0.12408</td>
      <td>0.57864</td>
      <td>...</td>
      <td>0.15282</td>
      <td>0.57489</td>
      <td>0.67302</td>
      <td>0.15282</td>
      <td>0.52582</td>
      <td>0.77929</td>
      <td>0.21898</td>
      <td>0.51153</td>
      <td>0.80413</td>
      <td>0.10398</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53615</td>
      <td>0.37769</td>
      <td>0.13030</td>
      <td>0.53569</td>
      <td>0.37772</td>
      <td>-0.20042</td>
      <td>0.57144</td>
      <td>0.43437</td>
      <td>0.12454</td>
      <td>0.57971</td>
      <td>...</td>
      <td>0.16054</td>
      <td>0.57415</td>
      <td>0.67451</td>
      <td>0.16054</td>
      <td>0.52544</td>
      <td>0.77919</td>
      <td>0.22771</td>
      <td>0.51147</td>
      <td>0.80321</td>
      <td>0.10035</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.53856</td>
      <td>0.38427</td>
      <td>0.13084</td>
      <td>0.53574</td>
      <td>0.38102</td>
      <td>-0.19494</td>
      <td>0.57926</td>
      <td>0.44747</td>
      <td>0.11030</td>
      <td>0.58055</td>
      <td>...</td>
      <td>0.15355</td>
      <td>0.57870</td>
      <td>0.67503</td>
      <td>0.15355</td>
      <td>0.52601</td>
      <td>0.77898</td>
      <td>0.21409</td>
      <td>0.51146</td>
      <td>0.80249</td>
      <td>0.07550</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>322</th>
      <td>0.52657</td>
      <td>0.32983</td>
      <td>0.12454</td>
      <td>0.52260</td>
      <td>0.32556</td>
      <td>-0.20620</td>
      <td>0.56130</td>
      <td>0.40830</td>
      <td>0.03999</td>
      <td>0.56973</td>
      <td>...</td>
      <td>0.23332</td>
      <td>0.52985</td>
      <td>0.65418</td>
      <td>0.23332</td>
      <td>0.52240</td>
      <td>0.76431</td>
      <td>0.35191</td>
      <td>0.51668</td>
      <td>0.80026</td>
      <td>0.06654</td>
    </tr>
    <tr>
      <th>323</th>
      <td>0.52637</td>
      <td>0.32987</td>
      <td>0.12436</td>
      <td>0.52274</td>
      <td>0.32567</td>
      <td>-0.20490</td>
      <td>0.56036</td>
      <td>0.40557</td>
      <td>0.04066</td>
      <td>0.56985</td>
      <td>...</td>
      <td>0.23266</td>
      <td>0.52983</td>
      <td>0.65415</td>
      <td>0.23266</td>
      <td>0.52239</td>
      <td>0.76402</td>
      <td>0.35173</td>
      <td>0.51676</td>
      <td>0.80032</td>
      <td>0.06374</td>
    </tr>
    <tr>
      <th>324</th>
      <td>0.52639</td>
      <td>0.32991</td>
      <td>0.13575</td>
      <td>0.52276</td>
      <td>0.32547</td>
      <td>-0.20174</td>
      <td>0.56001</td>
      <td>0.40588</td>
      <td>0.04626</td>
      <td>0.57024</td>
      <td>...</td>
      <td>0.23234</td>
      <td>0.53095</td>
      <td>0.65405</td>
      <td>0.23234</td>
      <td>0.52442</td>
      <td>0.76388</td>
      <td>0.35056</td>
      <td>0.51700</td>
      <td>0.80030</td>
      <td>0.03663</td>
    </tr>
    <tr>
      <th>325</th>
      <td>0.52632</td>
      <td>0.32991</td>
      <td>0.13755</td>
      <td>0.52275</td>
      <td>0.32540</td>
      <td>-0.20153</td>
      <td>0.55962</td>
      <td>0.40590</td>
      <td>0.04852</td>
      <td>0.57028</td>
      <td>...</td>
      <td>0.23175</td>
      <td>0.53133</td>
      <td>0.65404</td>
      <td>0.23175</td>
      <td>0.52457</td>
      <td>0.76419</td>
      <td>0.34602</td>
      <td>0.51714</td>
      <td>0.80029</td>
      <td>0.04124</td>
    </tr>
    <tr>
      <th>326</th>
      <td>0.52548</td>
      <td>0.33029</td>
      <td>0.13579</td>
      <td>0.52308</td>
      <td>0.32558</td>
      <td>-0.20441</td>
      <td>0.55859</td>
      <td>0.40647</td>
      <td>0.04891</td>
      <td>0.57006</td>
      <td>...</td>
      <td>0.22936</td>
      <td>0.53136</td>
      <td>0.65401</td>
      <td>0.22936</td>
      <td>0.52456</td>
      <td>0.76445</td>
      <td>0.34130</td>
      <td>0.51837</td>
      <td>0.80028</td>
      <td>0.05574</td>
    </tr>
  </tbody>
</table>
<p>327 rows × 36 columns</p>
</div>




```python
sqaut_bad_180_1 = pd.read_csv('datacsv\\sqaut_bad_180_1.csv')
sqaut_bad_180_1
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54732</td>
      <td>0.37247</td>
      <td>0.10728</td>
      <td>0.53484</td>
      <td>0.35652</td>
      <td>-0.15851</td>
      <td>0.55780</td>
      <td>0.38747</td>
      <td>0.17507</td>
      <td>0.53198</td>
      <td>...</td>
      <td>0.08501</td>
      <td>0.54855</td>
      <td>0.66627</td>
      <td>0.08501</td>
      <td>0.52130</td>
      <td>0.77837</td>
      <td>0.12844</td>
      <td>0.53320</td>
      <td>0.80237</td>
      <td>-0.06142</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54155</td>
      <td>0.37264</td>
      <td>0.12306</td>
      <td>0.53570</td>
      <td>0.36457</td>
      <td>-0.17431</td>
      <td>0.55605</td>
      <td>0.39019</td>
      <td>0.22816</td>
      <td>0.55098</td>
      <td>...</td>
      <td>0.18716</td>
      <td>0.55093</td>
      <td>0.66559</td>
      <td>0.18716</td>
      <td>0.52546</td>
      <td>0.75402</td>
      <td>0.28667</td>
      <td>0.53095</td>
      <td>0.80238</td>
      <td>-0.07550</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53658</td>
      <td>0.37151</td>
      <td>0.12141</td>
      <td>0.54110</td>
      <td>0.36538</td>
      <td>-0.19308</td>
      <td>0.55587</td>
      <td>0.39097</td>
      <td>0.23183</td>
      <td>0.56479</td>
      <td>...</td>
      <td>0.19487</td>
      <td>0.55261</td>
      <td>0.66612</td>
      <td>0.19487</td>
      <td>0.52540</td>
      <td>0.75945</td>
      <td>0.29986</td>
      <td>0.53053</td>
      <td>0.80322</td>
      <td>-0.05292</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53072</td>
      <td>0.37040</td>
      <td>0.12817</td>
      <td>0.54473</td>
      <td>0.36577</td>
      <td>-0.18936</td>
      <td>0.55309</td>
      <td>0.39508</td>
      <td>0.24767</td>
      <td>0.57251</td>
      <td>...</td>
      <td>0.22135</td>
      <td>0.55341</td>
      <td>0.66611</td>
      <td>0.22135</td>
      <td>0.52438</td>
      <td>0.75944</td>
      <td>0.34592</td>
      <td>0.52982</td>
      <td>0.80469</td>
      <td>-0.04112</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.53121</td>
      <td>0.36982</td>
      <td>0.12952</td>
      <td>0.54384</td>
      <td>0.36578</td>
      <td>-0.19817</td>
      <td>0.55452</td>
      <td>0.39184</td>
      <td>0.23771</td>
      <td>0.56771</td>
      <td>...</td>
      <td>0.17760</td>
      <td>0.56189</td>
      <td>0.66740</td>
      <td>0.17760</td>
      <td>0.52798</td>
      <td>0.75990</td>
      <td>0.26947</td>
      <td>0.52871</td>
      <td>0.80641</td>
      <td>-0.03978</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>341</th>
      <td>0.53832</td>
      <td>0.33256</td>
      <td>0.14102</td>
      <td>0.53076</td>
      <td>0.32868</td>
      <td>-0.20365</td>
      <td>0.56174</td>
      <td>0.39087</td>
      <td>0.09516</td>
      <td>0.56244</td>
      <td>...</td>
      <td>0.17400</td>
      <td>0.54051</td>
      <td>0.66286</td>
      <td>0.17400</td>
      <td>0.53501</td>
      <td>0.77661</td>
      <td>0.25257</td>
      <td>0.53629</td>
      <td>0.80203</td>
      <td>0.05471</td>
    </tr>
    <tr>
      <th>342</th>
      <td>0.53871</td>
      <td>0.33237</td>
      <td>0.14891</td>
      <td>0.53072</td>
      <td>0.32857</td>
      <td>-0.18669</td>
      <td>0.56110</td>
      <td>0.39152</td>
      <td>0.09477</td>
      <td>0.55380</td>
      <td>...</td>
      <td>0.14765</td>
      <td>0.54089</td>
      <td>0.66083</td>
      <td>0.14765</td>
      <td>0.53509</td>
      <td>0.77631</td>
      <td>0.21226</td>
      <td>0.53633</td>
      <td>0.80156</td>
      <td>0.02510</td>
    </tr>
    <tr>
      <th>343</th>
      <td>0.53880</td>
      <td>0.33196</td>
      <td>0.15030</td>
      <td>0.53069</td>
      <td>0.32826</td>
      <td>-0.18074</td>
      <td>0.56109</td>
      <td>0.39161</td>
      <td>0.08672</td>
      <td>0.55238</td>
      <td>...</td>
      <td>0.14519</td>
      <td>0.54114</td>
      <td>0.65950</td>
      <td>0.14519</td>
      <td>0.53565</td>
      <td>0.77558</td>
      <td>0.21134</td>
      <td>0.53658</td>
      <td>0.80136</td>
      <td>0.02290</td>
    </tr>
    <tr>
      <th>344</th>
      <td>0.53897</td>
      <td>0.33200</td>
      <td>0.14627</td>
      <td>0.53078</td>
      <td>0.32827</td>
      <td>-0.19231</td>
      <td>0.56262</td>
      <td>0.39149</td>
      <td>0.07213</td>
      <td>0.55432</td>
      <td>...</td>
      <td>0.16438</td>
      <td>0.54115</td>
      <td>0.65948</td>
      <td>0.16438</td>
      <td>0.53563</td>
      <td>0.77489</td>
      <td>0.24942</td>
      <td>0.53628</td>
      <td>0.80085</td>
      <td>0.05314</td>
    </tr>
    <tr>
      <th>345</th>
      <td>0.53910</td>
      <td>0.33189</td>
      <td>0.14543</td>
      <td>0.53080</td>
      <td>0.32790</td>
      <td>-0.19247</td>
      <td>0.56312</td>
      <td>0.39170</td>
      <td>0.07434</td>
      <td>0.55483</td>
      <td>...</td>
      <td>0.17154</td>
      <td>0.54145</td>
      <td>0.65951</td>
      <td>0.17154</td>
      <td>0.53582</td>
      <td>0.77494</td>
      <td>0.25935</td>
      <td>0.53630</td>
      <td>0.80095</td>
      <td>0.06500</td>
    </tr>
  </tbody>
</table>
<p>346 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand0_2 = pd.read_csv('datacsv\\sqaut_bad_hand0_2.csv')
sqaut_bad_hand0_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.51331</td>
      <td>0.38277</td>
      <td>-0.23466</td>
      <td>0.51440</td>
      <td>0.38588</td>
      <td>0.09783</td>
      <td>0.44900</td>
      <td>0.42273</td>
      <td>-0.29771</td>
      <td>0.46556</td>
      <td>...</td>
      <td>-0.00742</td>
      <td>0.53145</td>
      <td>0.66461</td>
      <td>-0.00742</td>
      <td>0.53532</td>
      <td>0.78245</td>
      <td>0.10429</td>
      <td>0.53704</td>
      <td>0.75824</td>
      <td>0.35992</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.51181</td>
      <td>0.38644</td>
      <td>-0.22053</td>
      <td>0.51923</td>
      <td>0.38629</td>
      <td>0.10821</td>
      <td>0.44799</td>
      <td>0.42154</td>
      <td>-0.27887</td>
      <td>0.46832</td>
      <td>...</td>
      <td>-0.00744</td>
      <td>0.53051</td>
      <td>0.66662</td>
      <td>-0.00744</td>
      <td>0.53595</td>
      <td>0.78352</td>
      <td>0.10344</td>
      <td>0.53916</td>
      <td>0.75782</td>
      <td>0.33298</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.51041</td>
      <td>0.39065</td>
      <td>-0.21888</td>
      <td>0.52054</td>
      <td>0.38899</td>
      <td>0.10669</td>
      <td>0.44699</td>
      <td>0.42060</td>
      <td>-0.26844</td>
      <td>0.46739</td>
      <td>...</td>
      <td>-0.00135</td>
      <td>0.53050</td>
      <td>0.67113</td>
      <td>-0.00135</td>
      <td>0.53613</td>
      <td>0.78423</td>
      <td>0.11857</td>
      <td>0.53986</td>
      <td>0.75737</td>
      <td>0.34096</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50969</td>
      <td>0.39256</td>
      <td>-0.21494</td>
      <td>0.52105</td>
      <td>0.39046</td>
      <td>0.10608</td>
      <td>0.44624</td>
      <td>0.41997</td>
      <td>-0.26690</td>
      <td>0.46690</td>
      <td>...</td>
      <td>-0.00078</td>
      <td>0.53049</td>
      <td>0.67276</td>
      <td>-0.00078</td>
      <td>0.53613</td>
      <td>0.78470</td>
      <td>0.11896</td>
      <td>0.54040</td>
      <td>0.75802</td>
      <td>0.33816</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50762</td>
      <td>0.39603</td>
      <td>-0.21580</td>
      <td>0.52122</td>
      <td>0.39374</td>
      <td>0.10250</td>
      <td>0.44241</td>
      <td>0.42002</td>
      <td>-0.26303</td>
      <td>0.46250</td>
      <td>...</td>
      <td>-0.00624</td>
      <td>0.53053</td>
      <td>0.67220</td>
      <td>-0.00624</td>
      <td>0.53581</td>
      <td>0.78471</td>
      <td>0.09952</td>
      <td>0.54073</td>
      <td>0.75439</td>
      <td>0.36315</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>228</th>
      <td>0.52897</td>
      <td>0.36838</td>
      <td>-0.23596</td>
      <td>0.52325</td>
      <td>0.37070</td>
      <td>0.05961</td>
      <td>0.52789</td>
      <td>0.46393</td>
      <td>-0.25504</td>
      <td>0.52319</td>
      <td>...</td>
      <td>-0.00770</td>
      <td>0.51979</td>
      <td>0.67285</td>
      <td>-0.00770</td>
      <td>0.53880</td>
      <td>0.78219</td>
      <td>0.09665</td>
      <td>0.53942</td>
      <td>0.75839</td>
      <td>0.27965</td>
    </tr>
    <tr>
      <th>229</th>
      <td>0.52837</td>
      <td>0.36838</td>
      <td>-0.23604</td>
      <td>0.52321</td>
      <td>0.37072</td>
      <td>0.05954</td>
      <td>0.52710</td>
      <td>0.46421</td>
      <td>-0.25682</td>
      <td>0.52303</td>
      <td>...</td>
      <td>-0.00754</td>
      <td>0.51984</td>
      <td>0.67285</td>
      <td>-0.00754</td>
      <td>0.53910</td>
      <td>0.78227</td>
      <td>0.09781</td>
      <td>0.53940</td>
      <td>0.75861</td>
      <td>0.28074</td>
    </tr>
    <tr>
      <th>230</th>
      <td>0.52755</td>
      <td>0.36834</td>
      <td>-0.23605</td>
      <td>0.52311</td>
      <td>0.37073</td>
      <td>0.05951</td>
      <td>0.52616</td>
      <td>0.46427</td>
      <td>-0.25679</td>
      <td>0.52286</td>
      <td>...</td>
      <td>-0.00741</td>
      <td>0.51996</td>
      <td>0.67280</td>
      <td>-0.00741</td>
      <td>0.53908</td>
      <td>0.78223</td>
      <td>0.09804</td>
      <td>0.53921</td>
      <td>0.75844</td>
      <td>0.28073</td>
    </tr>
    <tr>
      <th>231</th>
      <td>0.52714</td>
      <td>0.36831</td>
      <td>-0.23613</td>
      <td>0.52294</td>
      <td>0.37072</td>
      <td>0.05962</td>
      <td>0.52583</td>
      <td>0.46429</td>
      <td>-0.25685</td>
      <td>0.52269</td>
      <td>...</td>
      <td>-0.00714</td>
      <td>0.52004</td>
      <td>0.67279</td>
      <td>-0.00714</td>
      <td>0.53898</td>
      <td>0.78217</td>
      <td>0.09857</td>
      <td>0.53900</td>
      <td>0.75833</td>
      <td>0.28155</td>
    </tr>
    <tr>
      <th>232</th>
      <td>0.52667</td>
      <td>0.36831</td>
      <td>-0.23542</td>
      <td>0.52288</td>
      <td>0.37073</td>
      <td>0.06088</td>
      <td>0.52496</td>
      <td>0.46429</td>
      <td>-0.25568</td>
      <td>0.52256</td>
      <td>...</td>
      <td>-0.00708</td>
      <td>0.52010</td>
      <td>0.67279</td>
      <td>-0.00708</td>
      <td>0.53786</td>
      <td>0.78243</td>
      <td>0.09849</td>
      <td>0.53893</td>
      <td>0.75824</td>
      <td>0.28123</td>
    </tr>
  </tbody>
</table>
<p>233 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand25_2 = pd.read_csv('datacsv\\sqaut_bad_hand25_2.csv')
sqaut_bad_hand25_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.51090</td>
      <td>0.30440</td>
      <td>-0.28840</td>
      <td>0.49105</td>
      <td>0.30791</td>
      <td>0.07595</td>
      <td>0.47484</td>
      <td>0.39609</td>
      <td>-0.31762</td>
      <td>0.45865</td>
      <td>...</td>
      <td>-0.04219</td>
      <td>0.50251</td>
      <td>0.62103</td>
      <td>-0.04219</td>
      <td>0.50678</td>
      <td>0.75116</td>
      <td>0.07983</td>
      <td>0.47872</td>
      <td>0.70651</td>
      <td>0.41641</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.51263</td>
      <td>0.30434</td>
      <td>-0.27184</td>
      <td>0.49225</td>
      <td>0.30782</td>
      <td>0.09920</td>
      <td>0.47487</td>
      <td>0.37941</td>
      <td>-0.31028</td>
      <td>0.45866</td>
      <td>...</td>
      <td>-0.04286</td>
      <td>0.50253</td>
      <td>0.62548</td>
      <td>-0.04286</td>
      <td>0.50683</td>
      <td>0.74971</td>
      <td>0.08862</td>
      <td>0.47834</td>
      <td>0.70599</td>
      <td>0.41845</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.51261</td>
      <td>0.30410</td>
      <td>-0.26727</td>
      <td>0.49267</td>
      <td>0.30784</td>
      <td>0.10457</td>
      <td>0.46037</td>
      <td>0.36713</td>
      <td>-0.29231</td>
      <td>0.44929</td>
      <td>...</td>
      <td>-0.04286</td>
      <td>0.50430</td>
      <td>0.62883</td>
      <td>-0.04286</td>
      <td>0.50724</td>
      <td>0.74887</td>
      <td>0.11885</td>
      <td>0.47801</td>
      <td>0.70576</td>
      <td>0.41734</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.51245</td>
      <td>0.30391</td>
      <td>-0.26824</td>
      <td>0.49309</td>
      <td>0.30784</td>
      <td>0.10359</td>
      <td>0.45647</td>
      <td>0.36471</td>
      <td>-0.28751</td>
      <td>0.44682</td>
      <td>...</td>
      <td>-0.04285</td>
      <td>0.50518</td>
      <td>0.63015</td>
      <td>-0.04285</td>
      <td>0.50753</td>
      <td>0.74838</td>
      <td>0.12169</td>
      <td>0.47757</td>
      <td>0.70561</td>
      <td>0.41666</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.51246</td>
      <td>0.30402</td>
      <td>-0.26855</td>
      <td>0.49301</td>
      <td>0.30571</td>
      <td>0.10042</td>
      <td>0.45094</td>
      <td>0.35447</td>
      <td>-0.30908</td>
      <td>0.43439</td>
      <td>...</td>
      <td>-0.03324</td>
      <td>0.50592</td>
      <td>0.63017</td>
      <td>-0.03324</td>
      <td>0.50782</td>
      <td>0.74794</td>
      <td>0.12709</td>
      <td>0.47706</td>
      <td>0.70581</td>
      <td>0.41893</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>278</th>
      <td>0.52738</td>
      <td>0.30446</td>
      <td>-0.25744</td>
      <td>0.48415</td>
      <td>0.30567</td>
      <td>0.04151</td>
      <td>0.52121</td>
      <td>0.40543</td>
      <td>-0.27567</td>
      <td>0.47709</td>
      <td>...</td>
      <td>-0.04464</td>
      <td>0.50250</td>
      <td>0.62660</td>
      <td>-0.04464</td>
      <td>0.51147</td>
      <td>0.74372</td>
      <td>0.05129</td>
      <td>0.47643</td>
      <td>0.70501</td>
      <td>0.38242</td>
    </tr>
    <tr>
      <th>279</th>
      <td>0.52704</td>
      <td>0.30549</td>
      <td>-0.25713</td>
      <td>0.48515</td>
      <td>0.30582</td>
      <td>0.04187</td>
      <td>0.52125</td>
      <td>0.40579</td>
      <td>-0.27575</td>
      <td>0.47889</td>
      <td>...</td>
      <td>-0.04486</td>
      <td>0.50252</td>
      <td>0.62698</td>
      <td>-0.04486</td>
      <td>0.51149</td>
      <td>0.74385</td>
      <td>0.05032</td>
      <td>0.47646</td>
      <td>0.70515</td>
      <td>0.38481</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.52680</td>
      <td>0.30587</td>
      <td>-0.25678</td>
      <td>0.48548</td>
      <td>0.30572</td>
      <td>0.04393</td>
      <td>0.52127</td>
      <td>0.40605</td>
      <td>-0.27619</td>
      <td>0.47906</td>
      <td>...</td>
      <td>-0.04503</td>
      <td>0.50248</td>
      <td>0.62714</td>
      <td>-0.04503</td>
      <td>0.51149</td>
      <td>0.74386</td>
      <td>0.05026</td>
      <td>0.47646</td>
      <td>0.70519</td>
      <td>0.38812</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.52661</td>
      <td>0.30592</td>
      <td>-0.25765</td>
      <td>0.48557</td>
      <td>0.30510</td>
      <td>0.04400</td>
      <td>0.52129</td>
      <td>0.40624</td>
      <td>-0.27688</td>
      <td>0.47913</td>
      <td>...</td>
      <td>-0.04524</td>
      <td>0.50247</td>
      <td>0.62700</td>
      <td>-0.04524</td>
      <td>0.51150</td>
      <td>0.74356</td>
      <td>0.05043</td>
      <td>0.47651</td>
      <td>0.70508</td>
      <td>0.38360</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.52564</td>
      <td>0.30553</td>
      <td>-0.25864</td>
      <td>0.48590</td>
      <td>0.30417</td>
      <td>0.04422</td>
      <td>0.52105</td>
      <td>0.40622</td>
      <td>-0.27753</td>
      <td>0.47947</td>
      <td>...</td>
      <td>-0.04483</td>
      <td>0.50245</td>
      <td>0.62665</td>
      <td>-0.04483</td>
      <td>0.51150</td>
      <td>0.74350</td>
      <td>0.05152</td>
      <td>0.47661</td>
      <td>0.70490</td>
      <td>0.38460</td>
    </tr>
  </tbody>
</table>
<p>283 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand45_2 = pd.read_csv('datacsv\\sqaut_bad_hand45_2.csv')
sqaut_bad_hand45_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53090</td>
      <td>0.30771</td>
      <td>-0.18789</td>
      <td>0.46760</td>
      <td>0.31589</td>
      <td>0.06842</td>
      <td>0.51933</td>
      <td>0.39966</td>
      <td>-0.23689</td>
      <td>0.44044</td>
      <td>...</td>
      <td>-0.07219</td>
      <td>0.50459</td>
      <td>0.62736</td>
      <td>-0.07219</td>
      <td>0.51991</td>
      <td>0.74554</td>
      <td>0.04573</td>
      <td>0.46652</td>
      <td>0.70773</td>
      <td>0.32137</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53060</td>
      <td>0.30728</td>
      <td>-0.20194</td>
      <td>0.46744</td>
      <td>0.31576</td>
      <td>0.05513</td>
      <td>0.51933</td>
      <td>0.39909</td>
      <td>-0.25135</td>
      <td>0.43859</td>
      <td>...</td>
      <td>-0.05444</td>
      <td>0.50646</td>
      <td>0.62821</td>
      <td>-0.05444</td>
      <td>0.51994</td>
      <td>0.74519</td>
      <td>0.08615</td>
      <td>0.46480</td>
      <td>0.70809</td>
      <td>0.37060</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.52989</td>
      <td>0.30626</td>
      <td>-0.18885</td>
      <td>0.46738</td>
      <td>0.31524</td>
      <td>0.06082</td>
      <td>0.51840</td>
      <td>0.39637</td>
      <td>-0.23720</td>
      <td>0.43373</td>
      <td>...</td>
      <td>-0.04888</td>
      <td>0.50728</td>
      <td>0.62882</td>
      <td>-0.04888</td>
      <td>0.51998</td>
      <td>0.74482</td>
      <td>0.10453</td>
      <td>0.46380</td>
      <td>0.70865</td>
      <td>0.35142</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.52935</td>
      <td>0.30548</td>
      <td>-0.18563</td>
      <td>0.46736</td>
      <td>0.31480</td>
      <td>0.06403</td>
      <td>0.51772</td>
      <td>0.39485</td>
      <td>-0.23416</td>
      <td>0.43220</td>
      <td>...</td>
      <td>-0.04763</td>
      <td>0.50763</td>
      <td>0.62913</td>
      <td>-0.04763</td>
      <td>0.51998</td>
      <td>0.74460</td>
      <td>0.10477</td>
      <td>0.46311</td>
      <td>0.70879</td>
      <td>0.34717</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52849</td>
      <td>0.30423</td>
      <td>-0.18436</td>
      <td>0.46817</td>
      <td>0.31357</td>
      <td>0.07447</td>
      <td>0.51110</td>
      <td>0.39031</td>
      <td>-0.23825</td>
      <td>0.42885</td>
      <td>...</td>
      <td>-0.04998</td>
      <td>0.50762</td>
      <td>0.62897</td>
      <td>-0.04998</td>
      <td>0.51989</td>
      <td>0.74411</td>
      <td>0.09231</td>
      <td>0.46266</td>
      <td>0.70880</td>
      <td>0.34358</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>238</th>
      <td>0.54200</td>
      <td>0.30896</td>
      <td>-0.16501</td>
      <td>0.47165</td>
      <td>0.31020</td>
      <td>0.02889</td>
      <td>0.54302</td>
      <td>0.40476</td>
      <td>-0.19169</td>
      <td>0.46161</td>
      <td>...</td>
      <td>-0.05474</td>
      <td>0.51140</td>
      <td>0.62600</td>
      <td>-0.05474</td>
      <td>0.52294</td>
      <td>0.74174</td>
      <td>0.05431</td>
      <td>0.46694</td>
      <td>0.70537</td>
      <td>0.32273</td>
    </tr>
    <tr>
      <th>239</th>
      <td>0.54193</td>
      <td>0.30895</td>
      <td>-0.16489</td>
      <td>0.47070</td>
      <td>0.31057</td>
      <td>0.02521</td>
      <td>0.54256</td>
      <td>0.40478</td>
      <td>-0.18995</td>
      <td>0.46019</td>
      <td>...</td>
      <td>-0.05477</td>
      <td>0.51140</td>
      <td>0.62597</td>
      <td>-0.05477</td>
      <td>0.52283</td>
      <td>0.74157</td>
      <td>0.05521</td>
      <td>0.46693</td>
      <td>0.70537</td>
      <td>0.32496</td>
    </tr>
    <tr>
      <th>240</th>
      <td>0.54178</td>
      <td>0.30886</td>
      <td>-0.16289</td>
      <td>0.47011</td>
      <td>0.31073</td>
      <td>0.02833</td>
      <td>0.54220</td>
      <td>0.40476</td>
      <td>-0.18630</td>
      <td>0.45970</td>
      <td>...</td>
      <td>-0.05495</td>
      <td>0.51142</td>
      <td>0.62595</td>
      <td>-0.05495</td>
      <td>0.52279</td>
      <td>0.74128</td>
      <td>0.05342</td>
      <td>0.46691</td>
      <td>0.70530</td>
      <td>0.32368</td>
    </tr>
    <tr>
      <th>241</th>
      <td>0.54174</td>
      <td>0.30882</td>
      <td>-0.16246</td>
      <td>0.46963</td>
      <td>0.31072</td>
      <td>0.02664</td>
      <td>0.54184</td>
      <td>0.40471</td>
      <td>-0.18277</td>
      <td>0.45898</td>
      <td>...</td>
      <td>-0.05469</td>
      <td>0.51123</td>
      <td>0.62586</td>
      <td>-0.05469</td>
      <td>0.52270</td>
      <td>0.74059</td>
      <td>0.05746</td>
      <td>0.46682</td>
      <td>0.70458</td>
      <td>0.32414</td>
    </tr>
    <tr>
      <th>242</th>
      <td>0.54172</td>
      <td>0.30903</td>
      <td>-0.16193</td>
      <td>0.46935</td>
      <td>0.31144</td>
      <td>0.02802</td>
      <td>0.54156</td>
      <td>0.40505</td>
      <td>-0.18317</td>
      <td>0.45863</td>
      <td>...</td>
      <td>-0.05531</td>
      <td>0.51130</td>
      <td>0.62612</td>
      <td>-0.05531</td>
      <td>0.52264</td>
      <td>0.74049</td>
      <td>0.05783</td>
      <td>0.46676</td>
      <td>0.70454</td>
      <td>0.33248</td>
    </tr>
  </tbody>
</table>
<p>243 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand60_2 = pd.read_csv('datacsv\\sqaut_bad_hand60_2.csv')
sqaut_bad_hand60_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.52868</td>
      <td>0.30618</td>
      <td>-0.18155</td>
      <td>0.45331</td>
      <td>0.31790</td>
      <td>0.04101</td>
      <td>0.48109</td>
      <td>0.31875</td>
      <td>-0.35571</td>
      <td>0.39652</td>
      <td>...</td>
      <td>-0.01817</td>
      <td>0.51464</td>
      <td>0.62998</td>
      <td>-0.01817</td>
      <td>0.52561</td>
      <td>0.73431</td>
      <td>0.17132</td>
      <td>0.44891</td>
      <td>0.71340</td>
      <td>0.34910</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.52781</td>
      <td>0.30576</td>
      <td>-0.19813</td>
      <td>0.45774</td>
      <td>0.31750</td>
      <td>0.04112</td>
      <td>0.46552</td>
      <td>0.31472</td>
      <td>-0.34296</td>
      <td>0.40021</td>
      <td>...</td>
      <td>-0.00545</td>
      <td>0.51525</td>
      <td>0.62875</td>
      <td>-0.00545</td>
      <td>0.52629</td>
      <td>0.73452</td>
      <td>0.15432</td>
      <td>0.44896</td>
      <td>0.71307</td>
      <td>0.31589</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.52660</td>
      <td>0.30692</td>
      <td>-0.19917</td>
      <td>0.45993</td>
      <td>0.32037</td>
      <td>0.03951</td>
      <td>0.46890</td>
      <td>0.31099</td>
      <td>-0.35131</td>
      <td>0.40309</td>
      <td>...</td>
      <td>0.00361</td>
      <td>0.51690</td>
      <td>0.62931</td>
      <td>0.00361</td>
      <td>0.52667</td>
      <td>0.73485</td>
      <td>0.15541</td>
      <td>0.44896</td>
      <td>0.71270</td>
      <td>0.35860</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.52589</td>
      <td>0.30714</td>
      <td>-0.19826</td>
      <td>0.46107</td>
      <td>0.32157</td>
      <td>0.03931</td>
      <td>0.47060</td>
      <td>0.30798</td>
      <td>-0.35436</td>
      <td>0.40399</td>
      <td>...</td>
      <td>0.00168</td>
      <td>0.51795</td>
      <td>0.62956</td>
      <td>0.00168</td>
      <td>0.52677</td>
      <td>0.73503</td>
      <td>0.15419</td>
      <td>0.44896</td>
      <td>0.71258</td>
      <td>0.35657</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52486</td>
      <td>0.31016</td>
      <td>-0.19644</td>
      <td>0.46082</td>
      <td>0.32569</td>
      <td>0.03686</td>
      <td>0.47152</td>
      <td>0.30890</td>
      <td>-0.33812</td>
      <td>0.40406</td>
      <td>...</td>
      <td>-0.01613</td>
      <td>0.51923</td>
      <td>0.63161</td>
      <td>-0.01613</td>
      <td>0.52689</td>
      <td>0.73473</td>
      <td>0.15408</td>
      <td>0.44896</td>
      <td>0.71188</td>
      <td>0.21264</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>243</th>
      <td>0.53857</td>
      <td>0.30699</td>
      <td>-0.17546</td>
      <td>0.45680</td>
      <td>0.31096</td>
      <td>-0.06587</td>
      <td>0.54802</td>
      <td>0.40855</td>
      <td>-0.15338</td>
      <td>0.43869</td>
      <td>...</td>
      <td>-0.02780</td>
      <td>0.51589</td>
      <td>0.62919</td>
      <td>-0.02780</td>
      <td>0.52803</td>
      <td>0.74038</td>
      <td>0.12813</td>
      <td>0.45143</td>
      <td>0.71225</td>
      <td>0.29591</td>
    </tr>
    <tr>
      <th>244</th>
      <td>0.53867</td>
      <td>0.30721</td>
      <td>-0.17684</td>
      <td>0.45679</td>
      <td>0.31094</td>
      <td>-0.06675</td>
      <td>0.54902</td>
      <td>0.41021</td>
      <td>-0.15491</td>
      <td>0.43847</td>
      <td>...</td>
      <td>-0.02682</td>
      <td>0.51573</td>
      <td>0.62890</td>
      <td>-0.02682</td>
      <td>0.52801</td>
      <td>0.74040</td>
      <td>0.12767</td>
      <td>0.45141</td>
      <td>0.71230</td>
      <td>0.30319</td>
    </tr>
    <tr>
      <th>245</th>
      <td>0.53870</td>
      <td>0.30725</td>
      <td>-0.17625</td>
      <td>0.45679</td>
      <td>0.31081</td>
      <td>-0.06318</td>
      <td>0.54936</td>
      <td>0.41094</td>
      <td>-0.15479</td>
      <td>0.43841</td>
      <td>...</td>
      <td>-0.02599</td>
      <td>0.51546</td>
      <td>0.62844</td>
      <td>-0.02599</td>
      <td>0.52790</td>
      <td>0.74017</td>
      <td>0.12714</td>
      <td>0.45141</td>
      <td>0.71242</td>
      <td>0.30315</td>
    </tr>
    <tr>
      <th>246</th>
      <td>0.53882</td>
      <td>0.30734</td>
      <td>-0.17752</td>
      <td>0.45688</td>
      <td>0.31081</td>
      <td>-0.06222</td>
      <td>0.54956</td>
      <td>0.41119</td>
      <td>-0.15868</td>
      <td>0.43838</td>
      <td>...</td>
      <td>-0.02605</td>
      <td>0.51526</td>
      <td>0.62821</td>
      <td>-0.02605</td>
      <td>0.52791</td>
      <td>0.74021</td>
      <td>0.11769</td>
      <td>0.45141</td>
      <td>0.71244</td>
      <td>0.31685</td>
    </tr>
    <tr>
      <th>247</th>
      <td>0.53888</td>
      <td>0.30735</td>
      <td>-0.17354</td>
      <td>0.45698</td>
      <td>0.31080</td>
      <td>-0.05944</td>
      <td>0.54956</td>
      <td>0.41113</td>
      <td>-0.15190</td>
      <td>0.43880</td>
      <td>...</td>
      <td>-0.02668</td>
      <td>0.51517</td>
      <td>0.62816</td>
      <td>-0.02668</td>
      <td>0.52790</td>
      <td>0.74026</td>
      <td>0.11477</td>
      <td>0.45143</td>
      <td>0.71248</td>
      <td>0.31435</td>
    </tr>
  </tbody>
</table>
<p>248 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand90_2 = pd.read_csv('datacsv\\sqaut_bad_hand90_2.csv')
sqaut_bad_hand90_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54013</td>
      <td>0.30555</td>
      <td>-0.12085</td>
      <td>0.45005</td>
      <td>0.30507</td>
      <td>-0.17289</td>
      <td>0.59017</td>
      <td>0.33936</td>
      <td>-0.36432</td>
      <td>0.41204</td>
      <td>...</td>
      <td>0.00767</td>
      <td>0.54235</td>
      <td>0.63424</td>
      <td>0.00767</td>
      <td>0.55955</td>
      <td>0.73393</td>
      <td>0.24392</td>
      <td>0.45407</td>
      <td>0.74934</td>
      <td>0.23593</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54001</td>
      <td>0.30508</td>
      <td>-0.10566</td>
      <td>0.44929</td>
      <td>0.30519</td>
      <td>-0.15862</td>
      <td>0.58853</td>
      <td>0.33591</td>
      <td>-0.34060</td>
      <td>0.41256</td>
      <td>...</td>
      <td>0.03708</td>
      <td>0.54252</td>
      <td>0.63414</td>
      <td>0.03708</td>
      <td>0.55943</td>
      <td>0.73407</td>
      <td>0.28477</td>
      <td>0.45427</td>
      <td>0.74849</td>
      <td>0.20609</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54001</td>
      <td>0.30532</td>
      <td>-0.10951</td>
      <td>0.44923</td>
      <td>0.30566</td>
      <td>-0.16061</td>
      <td>0.58856</td>
      <td>0.32309</td>
      <td>-0.39905</td>
      <td>0.41492</td>
      <td>...</td>
      <td>0.03280</td>
      <td>0.54254</td>
      <td>0.63121</td>
      <td>0.03280</td>
      <td>0.55924</td>
      <td>0.73394</td>
      <td>0.27475</td>
      <td>0.45433</td>
      <td>0.74665</td>
      <td>0.17959</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54001</td>
      <td>0.30550</td>
      <td>-0.11466</td>
      <td>0.44920</td>
      <td>0.30604</td>
      <td>-0.16199</td>
      <td>0.58858</td>
      <td>0.31959</td>
      <td>-0.40837</td>
      <td>0.41621</td>
      <td>...</td>
      <td>0.03039</td>
      <td>0.54254</td>
      <td>0.62972</td>
      <td>0.03039</td>
      <td>0.55908</td>
      <td>0.73384</td>
      <td>0.26789</td>
      <td>0.45438</td>
      <td>0.74563</td>
      <td>0.17599</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54018</td>
      <td>0.31061</td>
      <td>-0.15027</td>
      <td>0.44933</td>
      <td>0.30996</td>
      <td>-0.16443</td>
      <td>0.58856</td>
      <td>0.31422</td>
      <td>-0.46406</td>
      <td>0.41703</td>
      <td>...</td>
      <td>0.02140</td>
      <td>0.54264</td>
      <td>0.62880</td>
      <td>0.02140</td>
      <td>0.55896</td>
      <td>0.73380</td>
      <td>0.23434</td>
      <td>0.45438</td>
      <td>0.74479</td>
      <td>0.18613</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>238</th>
      <td>0.54163</td>
      <td>0.30488</td>
      <td>-0.10847</td>
      <td>0.44799</td>
      <td>0.30432</td>
      <td>-0.13994</td>
      <td>0.55744</td>
      <td>0.40369</td>
      <td>-0.04428</td>
      <td>0.43814</td>
      <td>...</td>
      <td>0.09681</td>
      <td>0.53970</td>
      <td>0.62502</td>
      <td>0.09681</td>
      <td>0.55776</td>
      <td>0.73250</td>
      <td>0.30889</td>
      <td>0.45472</td>
      <td>0.74135</td>
      <td>0.20042</td>
    </tr>
    <tr>
      <th>239</th>
      <td>0.54163</td>
      <td>0.30479</td>
      <td>-0.10597</td>
      <td>0.44810</td>
      <td>0.30436</td>
      <td>-0.13900</td>
      <td>0.55739</td>
      <td>0.40350</td>
      <td>-0.04196</td>
      <td>0.43800</td>
      <td>...</td>
      <td>0.09774</td>
      <td>0.53967</td>
      <td>0.62458</td>
      <td>0.09774</td>
      <td>0.55765</td>
      <td>0.73212</td>
      <td>0.31096</td>
      <td>0.45491</td>
      <td>0.74118</td>
      <td>0.19570</td>
    </tr>
    <tr>
      <th>240</th>
      <td>0.54165</td>
      <td>0.30479</td>
      <td>-0.10259</td>
      <td>0.44818</td>
      <td>0.30439</td>
      <td>-0.13560</td>
      <td>0.55739</td>
      <td>0.40350</td>
      <td>-0.03941</td>
      <td>0.43789</td>
      <td>...</td>
      <td>0.09659</td>
      <td>0.53971</td>
      <td>0.62440</td>
      <td>0.09659</td>
      <td>0.55760</td>
      <td>0.73177</td>
      <td>0.31560</td>
      <td>0.45505</td>
      <td>0.74084</td>
      <td>0.20008</td>
    </tr>
    <tr>
      <th>241</th>
      <td>0.54218</td>
      <td>0.30467</td>
      <td>-0.10186</td>
      <td>0.44834</td>
      <td>0.30439</td>
      <td>-0.13526</td>
      <td>0.55751</td>
      <td>0.40351</td>
      <td>-0.03839</td>
      <td>0.43781</td>
      <td>...</td>
      <td>0.09543</td>
      <td>0.54006</td>
      <td>0.62442</td>
      <td>0.09543</td>
      <td>0.55770</td>
      <td>0.73169</td>
      <td>0.31893</td>
      <td>0.45510</td>
      <td>0.74084</td>
      <td>0.20310</td>
    </tr>
    <tr>
      <th>242</th>
      <td>0.54231</td>
      <td>0.30464</td>
      <td>-0.09975</td>
      <td>0.44839</td>
      <td>0.30439</td>
      <td>-0.13109</td>
      <td>0.55754</td>
      <td>0.40351</td>
      <td>-0.03716</td>
      <td>0.43751</td>
      <td>...</td>
      <td>0.09366</td>
      <td>0.54006</td>
      <td>0.62443</td>
      <td>0.09366</td>
      <td>0.55769</td>
      <td>0.73135</td>
      <td>0.31247</td>
      <td>0.45517</td>
      <td>0.74081</td>
      <td>0.20468</td>
    </tr>
  </tbody>
</table>
<p>243 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand105_2 = pd.read_csv('datacsv\\sqaut_bad_hand105_2.csv')
sqaut_bad_hand105_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54911</td>
      <td>0.31681</td>
      <td>0.04187</td>
      <td>0.47250</td>
      <td>0.30818</td>
      <td>-0.18497</td>
      <td>0.59954</td>
      <td>0.32444</td>
      <td>-0.06024</td>
      <td>0.51297</td>
      <td>...</td>
      <td>0.13893</td>
      <td>0.54662</td>
      <td>0.61630</td>
      <td>0.13893</td>
      <td>0.54897</td>
      <td>0.71391</td>
      <td>0.35611</td>
      <td>0.47422</td>
      <td>0.74285</td>
      <td>0.06170</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54715</td>
      <td>0.31755</td>
      <td>0.04892</td>
      <td>0.47353</td>
      <td>0.30793</td>
      <td>-0.19518</td>
      <td>0.59954</td>
      <td>0.32256</td>
      <td>0.06095</td>
      <td>0.51546</td>
      <td>...</td>
      <td>0.12758</td>
      <td>0.54671</td>
      <td>0.61194</td>
      <td>0.12758</td>
      <td>0.54911</td>
      <td>0.71370</td>
      <td>0.31673</td>
      <td>0.47419</td>
      <td>0.74186</td>
      <td>0.06296</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54597</td>
      <td>0.31850</td>
      <td>0.05582</td>
      <td>0.47619</td>
      <td>0.30875</td>
      <td>-0.19492</td>
      <td>0.59885</td>
      <td>0.32066</td>
      <td>0.07183</td>
      <td>0.52067</td>
      <td>...</td>
      <td>0.11439</td>
      <td>0.54670</td>
      <td>0.60579</td>
      <td>0.11439</td>
      <td>0.54923</td>
      <td>0.71350</td>
      <td>0.27875</td>
      <td>0.47418</td>
      <td>0.74083</td>
      <td>0.05818</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54533</td>
      <td>0.31912</td>
      <td>0.05905</td>
      <td>0.47724</td>
      <td>0.30923</td>
      <td>-0.19421</td>
      <td>0.59851</td>
      <td>0.31964</td>
      <td>0.07035</td>
      <td>0.52155</td>
      <td>...</td>
      <td>0.10428</td>
      <td>0.54670</td>
      <td>0.60388</td>
      <td>0.10428</td>
      <td>0.54940</td>
      <td>0.71350</td>
      <td>0.25784</td>
      <td>0.47412</td>
      <td>0.73947</td>
      <td>0.05778</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54490</td>
      <td>0.32485</td>
      <td>0.01915</td>
      <td>0.47823</td>
      <td>0.31329</td>
      <td>-0.23232</td>
      <td>0.59843</td>
      <td>0.31638</td>
      <td>0.04294</td>
      <td>0.51256</td>
      <td>...</td>
      <td>0.05618</td>
      <td>0.54597</td>
      <td>0.60249</td>
      <td>0.05618</td>
      <td>0.54919</td>
      <td>0.71287</td>
      <td>0.20521</td>
      <td>0.47403</td>
      <td>0.73746</td>
      <td>0.06563</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>243</th>
      <td>0.54306</td>
      <td>0.31151</td>
      <td>-0.00754</td>
      <td>0.46246</td>
      <td>0.30414</td>
      <td>-0.15807</td>
      <td>0.56244</td>
      <td>0.40468</td>
      <td>0.06412</td>
      <td>0.45236</td>
      <td>...</td>
      <td>0.14361</td>
      <td>0.54181</td>
      <td>0.61535</td>
      <td>0.14361</td>
      <td>0.55023</td>
      <td>0.71423</td>
      <td>0.33745</td>
      <td>0.47410</td>
      <td>0.74495</td>
      <td>0.07756</td>
    </tr>
    <tr>
      <th>244</th>
      <td>0.54305</td>
      <td>0.31144</td>
      <td>-0.01092</td>
      <td>0.46241</td>
      <td>0.30426</td>
      <td>-0.16202</td>
      <td>0.56267</td>
      <td>0.40466</td>
      <td>0.06170</td>
      <td>0.45166</td>
      <td>...</td>
      <td>0.14676</td>
      <td>0.54190</td>
      <td>0.61598</td>
      <td>0.14676</td>
      <td>0.55028</td>
      <td>0.71438</td>
      <td>0.34421</td>
      <td>0.47416</td>
      <td>0.74515</td>
      <td>0.08076</td>
    </tr>
    <tr>
      <th>245</th>
      <td>0.54305</td>
      <td>0.31102</td>
      <td>-0.01088</td>
      <td>0.46230</td>
      <td>0.30427</td>
      <td>-0.16505</td>
      <td>0.56268</td>
      <td>0.40464</td>
      <td>0.06196</td>
      <td>0.45130</td>
      <td>...</td>
      <td>0.16080</td>
      <td>0.54186</td>
      <td>0.61618</td>
      <td>0.16080</td>
      <td>0.55027</td>
      <td>0.71420</td>
      <td>0.37007</td>
      <td>0.47424</td>
      <td>0.74513</td>
      <td>0.08504</td>
    </tr>
    <tr>
      <th>246</th>
      <td>0.54290</td>
      <td>0.31105</td>
      <td>-0.00416</td>
      <td>0.46225</td>
      <td>0.30464</td>
      <td>-0.16451</td>
      <td>0.56244</td>
      <td>0.40485</td>
      <td>0.06971</td>
      <td>0.45087</td>
      <td>...</td>
      <td>0.17003</td>
      <td>0.54186</td>
      <td>0.61702</td>
      <td>0.17003</td>
      <td>0.55026</td>
      <td>0.71441</td>
      <td>0.37912</td>
      <td>0.47421</td>
      <td>0.74528</td>
      <td>0.08284</td>
    </tr>
    <tr>
      <th>247</th>
      <td>0.54248</td>
      <td>0.31057</td>
      <td>-0.00415</td>
      <td>0.46220</td>
      <td>0.30474</td>
      <td>-0.16415</td>
      <td>0.56100</td>
      <td>0.40451</td>
      <td>0.07062</td>
      <td>0.45088</td>
      <td>...</td>
      <td>0.17118</td>
      <td>0.54190</td>
      <td>0.61699</td>
      <td>0.17118</td>
      <td>0.55026</td>
      <td>0.71437</td>
      <td>0.38083</td>
      <td>0.47422</td>
      <td>0.74521</td>
      <td>0.07279</td>
    </tr>
  </tbody>
</table>
<p>248 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand135_2 = pd.read_csv('datacsv\\sqaut_bad_hand135_2.csv')
sqaut_bad_hand135_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53494</td>
      <td>0.31382</td>
      <td>0.04567</td>
      <td>0.47315</td>
      <td>0.30181</td>
      <td>-0.19913</td>
      <td>0.55632</td>
      <td>0.39718</td>
      <td>0.11227</td>
      <td>0.48145</td>
      <td>...</td>
      <td>0.21268</td>
      <td>0.53686</td>
      <td>0.61349</td>
      <td>0.21268</td>
      <td>0.53291</td>
      <td>0.70893</td>
      <td>0.39028</td>
      <td>0.47929</td>
      <td>0.74798</td>
      <td>0.12025</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53503</td>
      <td>0.31314</td>
      <td>0.05099</td>
      <td>0.47315</td>
      <td>0.30188</td>
      <td>-0.19864</td>
      <td>0.56014</td>
      <td>0.39521</td>
      <td>0.11327</td>
      <td>0.48473</td>
      <td>...</td>
      <td>0.21320</td>
      <td>0.53767</td>
      <td>0.61120</td>
      <td>0.21320</td>
      <td>0.53460</td>
      <td>0.70841</td>
      <td>0.39250</td>
      <td>0.47972</td>
      <td>0.74795</td>
      <td>0.13967</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53578</td>
      <td>0.31314</td>
      <td>0.05904</td>
      <td>0.47317</td>
      <td>0.30206</td>
      <td>-0.19873</td>
      <td>0.56746</td>
      <td>0.39295</td>
      <td>0.11659</td>
      <td>0.48588</td>
      <td>...</td>
      <td>0.21767</td>
      <td>0.53783</td>
      <td>0.61114</td>
      <td>0.21767</td>
      <td>0.53550</td>
      <td>0.70790</td>
      <td>0.40544</td>
      <td>0.47981</td>
      <td>0.74804</td>
      <td>0.13751</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53614</td>
      <td>0.31316</td>
      <td>0.05998</td>
      <td>0.47320</td>
      <td>0.30224</td>
      <td>-0.19919</td>
      <td>0.56928</td>
      <td>0.39195</td>
      <td>0.11770</td>
      <td>0.48663</td>
      <td>...</td>
      <td>0.22038</td>
      <td>0.53795</td>
      <td>0.61119</td>
      <td>0.22038</td>
      <td>0.53609</td>
      <td>0.70770</td>
      <td>0.40940</td>
      <td>0.47990</td>
      <td>0.74808</td>
      <td>0.13901</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.53598</td>
      <td>0.31332</td>
      <td>0.06284</td>
      <td>0.47355</td>
      <td>0.30224</td>
      <td>-0.20037</td>
      <td>0.57212</td>
      <td>0.38651</td>
      <td>0.12123</td>
      <td>0.49545</td>
      <td>...</td>
      <td>0.22464</td>
      <td>0.53836</td>
      <td>0.61112</td>
      <td>0.22464</td>
      <td>0.53628</td>
      <td>0.70771</td>
      <td>0.42511</td>
      <td>0.47990</td>
      <td>0.74842</td>
      <td>0.13651</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>238</th>
      <td>0.52737</td>
      <td>0.30965</td>
      <td>0.06858</td>
      <td>0.46106</td>
      <td>0.30285</td>
      <td>-0.19708</td>
      <td>0.53681</td>
      <td>0.40273</td>
      <td>0.12963</td>
      <td>0.45925</td>
      <td>...</td>
      <td>0.18211</td>
      <td>0.53242</td>
      <td>0.60572</td>
      <td>0.18211</td>
      <td>0.53313</td>
      <td>0.70806</td>
      <td>0.34656</td>
      <td>0.47710</td>
      <td>0.74562</td>
      <td>0.01647</td>
    </tr>
    <tr>
      <th>239</th>
      <td>0.52777</td>
      <td>0.30965</td>
      <td>0.06756</td>
      <td>0.46120</td>
      <td>0.30298</td>
      <td>-0.19361</td>
      <td>0.53749</td>
      <td>0.40271</td>
      <td>0.12896</td>
      <td>0.45978</td>
      <td>...</td>
      <td>0.17619</td>
      <td>0.53268</td>
      <td>0.60569</td>
      <td>0.17619</td>
      <td>0.53319</td>
      <td>0.70776</td>
      <td>0.34269</td>
      <td>0.47723</td>
      <td>0.74534</td>
      <td>0.02056</td>
    </tr>
    <tr>
      <th>240</th>
      <td>0.52792</td>
      <td>0.30965</td>
      <td>0.06708</td>
      <td>0.46153</td>
      <td>0.30298</td>
      <td>-0.19280</td>
      <td>0.53793</td>
      <td>0.40269</td>
      <td>0.12976</td>
      <td>0.46007</td>
      <td>...</td>
      <td>0.17212</td>
      <td>0.53279</td>
      <td>0.60565</td>
      <td>0.17212</td>
      <td>0.53333</td>
      <td>0.70738</td>
      <td>0.33916</td>
      <td>0.47726</td>
      <td>0.74532</td>
      <td>0.01999</td>
    </tr>
    <tr>
      <th>241</th>
      <td>0.52810</td>
      <td>0.30956</td>
      <td>0.06571</td>
      <td>0.46203</td>
      <td>0.30265</td>
      <td>-0.19196</td>
      <td>0.53801</td>
      <td>0.40268</td>
      <td>0.12878</td>
      <td>0.46049</td>
      <td>...</td>
      <td>0.16865</td>
      <td>0.53317</td>
      <td>0.60552</td>
      <td>0.16865</td>
      <td>0.53359</td>
      <td>0.70722</td>
      <td>0.33843</td>
      <td>0.47753</td>
      <td>0.74528</td>
      <td>0.02284</td>
    </tr>
    <tr>
      <th>242</th>
      <td>0.52830</td>
      <td>0.30973</td>
      <td>0.06551</td>
      <td>0.46201</td>
      <td>0.30331</td>
      <td>-0.18976</td>
      <td>0.53855</td>
      <td>0.40285</td>
      <td>0.12856</td>
      <td>0.46046</td>
      <td>...</td>
      <td>0.17156</td>
      <td>0.53329</td>
      <td>0.60555</td>
      <td>0.17156</td>
      <td>0.53401</td>
      <td>0.70713</td>
      <td>0.34011</td>
      <td>0.47753</td>
      <td>0.74527</td>
      <td>0.01685</td>
    </tr>
  </tbody>
</table>
<p>243 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand155_2 = pd.read_csv('datacsv\\sqaut_bad_hand155_2.csv')
sqaut_bad_hand155_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.51127</td>
      <td>0.31495</td>
      <td>0.04297</td>
      <td>0.48515</td>
      <td>0.30745</td>
      <td>-0.27264</td>
      <td>0.53428</td>
      <td>0.39314</td>
      <td>0.09242</td>
      <td>0.53323</td>
      <td>...</td>
      <td>0.27052</td>
      <td>0.52649</td>
      <td>0.60527</td>
      <td>0.27052</td>
      <td>0.52511</td>
      <td>0.70670</td>
      <td>0.46894</td>
      <td>0.49042</td>
      <td>0.74949</td>
      <td>0.18450</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.51325</td>
      <td>0.31192</td>
      <td>0.07450</td>
      <td>0.48532</td>
      <td>0.30738</td>
      <td>-0.27058</td>
      <td>0.53876</td>
      <td>0.38496</td>
      <td>0.12662</td>
      <td>0.52993</td>
      <td>...</td>
      <td>0.27088</td>
      <td>0.52670</td>
      <td>0.60436</td>
      <td>0.27088</td>
      <td>0.52500</td>
      <td>0.70621</td>
      <td>0.46675</td>
      <td>0.49040</td>
      <td>0.74923</td>
      <td>0.14241</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.51204</td>
      <td>0.31055</td>
      <td>0.07365</td>
      <td>0.48792</td>
      <td>0.30694</td>
      <td>-0.26704</td>
      <td>0.52512</td>
      <td>0.38543</td>
      <td>0.11509</td>
      <td>0.54796</td>
      <td>...</td>
      <td>0.27283</td>
      <td>0.52669</td>
      <td>0.60131</td>
      <td>0.27283</td>
      <td>0.52486</td>
      <td>0.70554</td>
      <td>0.46682</td>
      <td>0.49003</td>
      <td>0.74870</td>
      <td>0.13202</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.51147</td>
      <td>0.31015</td>
      <td>0.07408</td>
      <td>0.48908</td>
      <td>0.30680</td>
      <td>-0.26336</td>
      <td>0.52128</td>
      <td>0.38643</td>
      <td>0.11081</td>
      <td>0.55185</td>
      <td>...</td>
      <td>0.27354</td>
      <td>0.52618</td>
      <td>0.60105</td>
      <td>0.27354</td>
      <td>0.52419</td>
      <td>0.70549</td>
      <td>0.46658</td>
      <td>0.48987</td>
      <td>0.74869</td>
      <td>0.13324</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.51214</td>
      <td>0.30907</td>
      <td>0.06840</td>
      <td>0.48937</td>
      <td>0.30724</td>
      <td>-0.27557</td>
      <td>0.55510</td>
      <td>0.36079</td>
      <td>0.13352</td>
      <td>0.55448</td>
      <td>...</td>
      <td>0.27197</td>
      <td>0.52586</td>
      <td>0.60098</td>
      <td>0.27197</td>
      <td>0.52347</td>
      <td>0.70549</td>
      <td>0.46217</td>
      <td>0.48947</td>
      <td>0.74862</td>
      <td>0.14504</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>278</th>
      <td>0.52162</td>
      <td>0.31041</td>
      <td>0.08659</td>
      <td>0.47418</td>
      <td>0.30172</td>
      <td>-0.24939</td>
      <td>0.52866</td>
      <td>0.40382</td>
      <td>0.14680</td>
      <td>0.47641</td>
      <td>...</td>
      <td>0.21105</td>
      <td>0.52944</td>
      <td>0.61665</td>
      <td>0.21105</td>
      <td>0.51955</td>
      <td>0.70485</td>
      <td>0.36716</td>
      <td>0.48663</td>
      <td>0.74758</td>
      <td>0.14865</td>
    </tr>
    <tr>
      <th>279</th>
      <td>0.52058</td>
      <td>0.31024</td>
      <td>0.08228</td>
      <td>0.47430</td>
      <td>0.30172</td>
      <td>-0.25391</td>
      <td>0.52706</td>
      <td>0.40373</td>
      <td>0.14210</td>
      <td>0.47639</td>
      <td>...</td>
      <td>0.21348</td>
      <td>0.52930</td>
      <td>0.61658</td>
      <td>0.21348</td>
      <td>0.51884</td>
      <td>0.70507</td>
      <td>0.37131</td>
      <td>0.48658</td>
      <td>0.74764</td>
      <td>0.15431</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.52006</td>
      <td>0.31008</td>
      <td>0.08032</td>
      <td>0.47431</td>
      <td>0.30174</td>
      <td>-0.25410</td>
      <td>0.52608</td>
      <td>0.40372</td>
      <td>0.14038</td>
      <td>0.47637</td>
      <td>...</td>
      <td>0.21391</td>
      <td>0.52921</td>
      <td>0.61664</td>
      <td>0.21391</td>
      <td>0.51876</td>
      <td>0.70515</td>
      <td>0.37227</td>
      <td>0.48657</td>
      <td>0.74770</td>
      <td>0.15819</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.51992</td>
      <td>0.30963</td>
      <td>0.08036</td>
      <td>0.47436</td>
      <td>0.30162</td>
      <td>-0.25496</td>
      <td>0.52570</td>
      <td>0.40370</td>
      <td>0.14076</td>
      <td>0.47636</td>
      <td>...</td>
      <td>0.21351</td>
      <td>0.52921</td>
      <td>0.61611</td>
      <td>0.21351</td>
      <td>0.51878</td>
      <td>0.70502</td>
      <td>0.37196</td>
      <td>0.48661</td>
      <td>0.74750</td>
      <td>0.15566</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.51935</td>
      <td>0.30834</td>
      <td>0.07888</td>
      <td>0.47482</td>
      <td>0.30123</td>
      <td>-0.26128</td>
      <td>0.52482</td>
      <td>0.40340</td>
      <td>0.13969</td>
      <td>0.47643</td>
      <td>...</td>
      <td>0.21328</td>
      <td>0.52899</td>
      <td>0.61305</td>
      <td>0.21328</td>
      <td>0.51880</td>
      <td>0.70463</td>
      <td>0.37116</td>
      <td>0.48670</td>
      <td>0.74736</td>
      <td>0.15425</td>
    </tr>
  </tbody>
</table>
<p>283 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand180_2 = pd.read_csv('datacsv\\sqaut_bad_hand180_2.csv')
sqaut_bad_hand180_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.48804</td>
      <td>0.38231</td>
      <td>0.10296</td>
      <td>0.49011</td>
      <td>0.38890</td>
      <td>-0.21972</td>
      <td>0.53695</td>
      <td>0.42306</td>
      <td>0.18521</td>
      <td>0.54869</td>
      <td>...</td>
      <td>0.20460</td>
      <td>0.46891</td>
      <td>0.65638</td>
      <td>0.20460</td>
      <td>0.46415</td>
      <td>0.76161</td>
      <td>0.33055</td>
      <td>0.46259</td>
      <td>0.78281</td>
      <td>0.10797</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.48721</td>
      <td>0.38367</td>
      <td>0.08857</td>
      <td>0.49039</td>
      <td>0.39049</td>
      <td>-0.22540</td>
      <td>0.53706</td>
      <td>0.42307</td>
      <td>0.13746</td>
      <td>0.55367</td>
      <td>...</td>
      <td>0.22023</td>
      <td>0.46843</td>
      <td>0.65997</td>
      <td>0.22023</td>
      <td>0.46415</td>
      <td>0.76159</td>
      <td>0.35721</td>
      <td>0.46259</td>
      <td>0.78375</td>
      <td>0.14236</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.48739</td>
      <td>0.38736</td>
      <td>0.06918</td>
      <td>0.49073</td>
      <td>0.39229</td>
      <td>-0.23793</td>
      <td>0.54474</td>
      <td>0.42152</td>
      <td>0.11603</td>
      <td>0.56024</td>
      <td>...</td>
      <td>0.21900</td>
      <td>0.46799</td>
      <td>0.66231</td>
      <td>0.21900</td>
      <td>0.46393</td>
      <td>0.76249</td>
      <td>0.35227</td>
      <td>0.46251</td>
      <td>0.78474</td>
      <td>0.14093</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.48759</td>
      <td>0.38837</td>
      <td>0.06437</td>
      <td>0.49109</td>
      <td>0.39373</td>
      <td>-0.24387</td>
      <td>0.54630</td>
      <td>0.41912</td>
      <td>0.11581</td>
      <td>0.56102</td>
      <td>...</td>
      <td>0.21809</td>
      <td>0.46691</td>
      <td>0.66353</td>
      <td>0.21809</td>
      <td>0.46371</td>
      <td>0.76267</td>
      <td>0.35025</td>
      <td>0.46249</td>
      <td>0.78497</td>
      <td>0.14056</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.48934</td>
      <td>0.39295</td>
      <td>0.06231</td>
      <td>0.49204</td>
      <td>0.39692</td>
      <td>-0.24674</td>
      <td>0.55185</td>
      <td>0.41814</td>
      <td>0.11203</td>
      <td>0.56229</td>
      <td>...</td>
      <td>0.21657</td>
      <td>0.46580</td>
      <td>0.66310</td>
      <td>0.21657</td>
      <td>0.46339</td>
      <td>0.76211</td>
      <td>0.34754</td>
      <td>0.46243</td>
      <td>0.78495</td>
      <td>0.13419</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>228</th>
      <td>0.47511</td>
      <td>0.36645</td>
      <td>0.08861</td>
      <td>0.47187</td>
      <td>0.36569</td>
      <td>-0.22216</td>
      <td>0.46816</td>
      <td>0.45691</td>
      <td>0.09754</td>
      <td>0.46832</td>
      <td>...</td>
      <td>0.18519</td>
      <td>0.48050</td>
      <td>0.65095</td>
      <td>0.18519</td>
      <td>0.46904</td>
      <td>0.76039</td>
      <td>0.30057</td>
      <td>0.46417</td>
      <td>0.78236</td>
      <td>0.07739</td>
    </tr>
    <tr>
      <th>229</th>
      <td>0.47535</td>
      <td>0.36646</td>
      <td>0.08997</td>
      <td>0.47259</td>
      <td>0.36568</td>
      <td>-0.22242</td>
      <td>0.46841</td>
      <td>0.45690</td>
      <td>0.09901</td>
      <td>0.46921</td>
      <td>...</td>
      <td>0.18111</td>
      <td>0.48016</td>
      <td>0.65098</td>
      <td>0.18111</td>
      <td>0.46541</td>
      <td>0.75828</td>
      <td>0.29060</td>
      <td>0.46421</td>
      <td>0.78267</td>
      <td>0.07340</td>
    </tr>
    <tr>
      <th>230</th>
      <td>0.47535</td>
      <td>0.36647</td>
      <td>0.09436</td>
      <td>0.47393</td>
      <td>0.36558</td>
      <td>-0.22044</td>
      <td>0.46793</td>
      <td>0.45689</td>
      <td>0.10237</td>
      <td>0.47088</td>
      <td>...</td>
      <td>0.17954</td>
      <td>0.47993</td>
      <td>0.65097</td>
      <td>0.17954</td>
      <td>0.46414</td>
      <td>0.75703</td>
      <td>0.28663</td>
      <td>0.46421</td>
      <td>0.78271</td>
      <td>0.06871</td>
    </tr>
    <tr>
      <th>231</th>
      <td>0.47538</td>
      <td>0.36647</td>
      <td>0.09430</td>
      <td>0.47467</td>
      <td>0.36561</td>
      <td>-0.22076</td>
      <td>0.46759</td>
      <td>0.45690</td>
      <td>0.10277</td>
      <td>0.47127</td>
      <td>...</td>
      <td>0.18015</td>
      <td>0.47952</td>
      <td>0.65093</td>
      <td>0.18015</td>
      <td>0.46328</td>
      <td>0.75606</td>
      <td>0.28872</td>
      <td>0.46421</td>
      <td>0.78274</td>
      <td>0.07012</td>
    </tr>
    <tr>
      <th>232</th>
      <td>0.47557</td>
      <td>0.36656</td>
      <td>0.09642</td>
      <td>0.47524</td>
      <td>0.36568</td>
      <td>-0.22055</td>
      <td>0.46746</td>
      <td>0.45697</td>
      <td>0.10487</td>
      <td>0.47162</td>
      <td>...</td>
      <td>0.17952</td>
      <td>0.47919</td>
      <td>0.65094</td>
      <td>0.17952</td>
      <td>0.46266</td>
      <td>0.75604</td>
      <td>0.28652</td>
      <td>0.46419</td>
      <td>0.78295</td>
      <td>0.06889</td>
    </tr>
  </tbody>
</table>
<p>233 rows × 36 columns</p>
</div>




```python
sqaut_bad_0_2 = pd.read_csv('datacsv\\sqaut_bad_0_2.csv')
sqaut_bad_0_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.49343</td>
      <td>0.30860</td>
      <td>-0.21373</td>
      <td>0.50116</td>
      <td>0.31125</td>
      <td>0.11228</td>
      <td>0.44445</td>
      <td>0.35167</td>
      <td>-0.15781</td>
      <td>0.46901</td>
      <td>...</td>
      <td>-0.06829</td>
      <td>0.49226</td>
      <td>0.64167</td>
      <td>-0.06829</td>
      <td>0.49512</td>
      <td>0.77164</td>
      <td>-0.02242</td>
      <td>0.49841</td>
      <td>0.74716</td>
      <td>0.27553</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.49381</td>
      <td>0.30866</td>
      <td>-0.21298</td>
      <td>0.49967</td>
      <td>0.31352</td>
      <td>0.11828</td>
      <td>0.44564</td>
      <td>0.35199</td>
      <td>-0.16979</td>
      <td>0.46846</td>
      <td>...</td>
      <td>-0.06893</td>
      <td>0.49416</td>
      <td>0.64338</td>
      <td>-0.06893</td>
      <td>0.49523</td>
      <td>0.77073</td>
      <td>-0.01541</td>
      <td>0.49881</td>
      <td>0.74753</td>
      <td>0.27265</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.49399</td>
      <td>0.31060</td>
      <td>-0.20941</td>
      <td>0.49922</td>
      <td>0.31763</td>
      <td>0.11838</td>
      <td>0.44910</td>
      <td>0.35289</td>
      <td>-0.17093</td>
      <td>0.46819</td>
      <td>...</td>
      <td>-0.06894</td>
      <td>0.49573</td>
      <td>0.64472</td>
      <td>-0.06894</td>
      <td>0.49527</td>
      <td>0.77015</td>
      <td>-0.01474</td>
      <td>0.49913</td>
      <td>0.74763</td>
      <td>0.26749</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.49399</td>
      <td>0.31091</td>
      <td>-0.20718</td>
      <td>0.49886</td>
      <td>0.31905</td>
      <td>0.11793</td>
      <td>0.45035</td>
      <td>0.35326</td>
      <td>-0.17003</td>
      <td>0.46819</td>
      <td>...</td>
      <td>-0.06555</td>
      <td>0.49666</td>
      <td>0.64493</td>
      <td>-0.06555</td>
      <td>0.49521</td>
      <td>0.76946</td>
      <td>-0.00787</td>
      <td>0.49938</td>
      <td>0.74754</td>
      <td>0.26777</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.49367</td>
      <td>0.31499</td>
      <td>-0.20088</td>
      <td>0.49820</td>
      <td>0.32259</td>
      <td>0.12198</td>
      <td>0.44379</td>
      <td>0.35580</td>
      <td>-0.14404</td>
      <td>0.45924</td>
      <td>...</td>
      <td>-0.06405</td>
      <td>0.49843</td>
      <td>0.64779</td>
      <td>-0.06405</td>
      <td>0.49517</td>
      <td>0.76934</td>
      <td>-0.00801</td>
      <td>0.49964</td>
      <td>0.74852</td>
      <td>0.26367</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.50839</td>
      <td>0.29397</td>
      <td>-0.21397</td>
      <td>0.51476</td>
      <td>0.29833</td>
      <td>0.12743</td>
      <td>0.47809</td>
      <td>0.39540</td>
      <td>-0.14052</td>
      <td>0.49668</td>
      <td>...</td>
      <td>-0.03602</td>
      <td>0.48697</td>
      <td>0.63442</td>
      <td>-0.03602</td>
      <td>0.49337</td>
      <td>0.76580</td>
      <td>0.04045</td>
      <td>0.49841</td>
      <td>0.74909</td>
      <td>0.24715</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.50815</td>
      <td>0.29402</td>
      <td>-0.21394</td>
      <td>0.51465</td>
      <td>0.29824</td>
      <td>0.12650</td>
      <td>0.47818</td>
      <td>0.39760</td>
      <td>-0.13888</td>
      <td>0.49595</td>
      <td>...</td>
      <td>-0.03497</td>
      <td>0.48696</td>
      <td>0.63440</td>
      <td>-0.03497</td>
      <td>0.49343</td>
      <td>0.76575</td>
      <td>0.04483</td>
      <td>0.49840</td>
      <td>0.74907</td>
      <td>0.24982</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.50812</td>
      <td>0.29424</td>
      <td>-0.21879</td>
      <td>0.51449</td>
      <td>0.29780</td>
      <td>0.12368</td>
      <td>0.47810</td>
      <td>0.39749</td>
      <td>-0.14297</td>
      <td>0.49574</td>
      <td>...</td>
      <td>-0.02952</td>
      <td>0.48699</td>
      <td>0.63447</td>
      <td>-0.02952</td>
      <td>0.49362</td>
      <td>0.76559</td>
      <td>0.05685</td>
      <td>0.49828</td>
      <td>0.74887</td>
      <td>0.26040</td>
    </tr>
    <tr>
      <th>283</th>
      <td>0.50807</td>
      <td>0.29446</td>
      <td>-0.21991</td>
      <td>0.51439</td>
      <td>0.29749</td>
      <td>0.12223</td>
      <td>0.47787</td>
      <td>0.39761</td>
      <td>-0.14398</td>
      <td>0.49547</td>
      <td>...</td>
      <td>-0.02796</td>
      <td>0.48703</td>
      <td>0.63448</td>
      <td>-0.02796</td>
      <td>0.49375</td>
      <td>0.76544</td>
      <td>0.05863</td>
      <td>0.49820</td>
      <td>0.74871</td>
      <td>0.26210</td>
    </tr>
    <tr>
      <th>284</th>
      <td>0.50770</td>
      <td>0.29515</td>
      <td>-0.21800</td>
      <td>0.51422</td>
      <td>0.29809</td>
      <td>0.12261</td>
      <td>0.47638</td>
      <td>0.39770</td>
      <td>-0.14028</td>
      <td>0.49504</td>
      <td>...</td>
      <td>-0.02817</td>
      <td>0.48703</td>
      <td>0.63454</td>
      <td>-0.02817</td>
      <td>0.49374</td>
      <td>0.76557</td>
      <td>0.05669</td>
      <td>0.49818</td>
      <td>0.74886</td>
      <td>0.25880</td>
    </tr>
  </tbody>
</table>
<p>285 rows × 36 columns</p>
</div>




```python
sqaut_bad_25_2 = pd.read_csv('datacsv\\sqaut_bad_25_2.csv')
sqaut_bad_25_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.48435</td>
      <td>0.34338</td>
      <td>-0.19435</td>
      <td>0.46659</td>
      <td>0.35470</td>
      <td>0.08967</td>
      <td>0.42908</td>
      <td>0.35614</td>
      <td>-0.19272</td>
      <td>0.41629</td>
      <td>...</td>
      <td>-0.18031</td>
      <td>0.51132</td>
      <td>0.64353</td>
      <td>-0.18031</td>
      <td>0.50330</td>
      <td>0.76291</td>
      <td>-0.18291</td>
      <td>0.47318</td>
      <td>0.70948</td>
      <td>0.29332</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.48423</td>
      <td>0.34473</td>
      <td>-0.19343</td>
      <td>0.46993</td>
      <td>0.35528</td>
      <td>0.09517</td>
      <td>0.42630</td>
      <td>0.36274</td>
      <td>-0.19249</td>
      <td>0.41927</td>
      <td>...</td>
      <td>-0.10475</td>
      <td>0.50990</td>
      <td>0.64607</td>
      <td>-0.10475</td>
      <td>0.50269</td>
      <td>0.76264</td>
      <td>-0.09265</td>
      <td>0.47583</td>
      <td>0.71138</td>
      <td>0.27579</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.48353</td>
      <td>0.34822</td>
      <td>-0.18101</td>
      <td>0.47130</td>
      <td>0.35907</td>
      <td>0.11658</td>
      <td>0.42646</td>
      <td>0.36304</td>
      <td>-0.18995</td>
      <td>0.42190</td>
      <td>...</td>
      <td>-0.12350</td>
      <td>0.50752</td>
      <td>0.64673</td>
      <td>-0.12350</td>
      <td>0.50241</td>
      <td>0.76057</td>
      <td>-0.12467</td>
      <td>0.47886</td>
      <td>0.71628</td>
      <td>0.17852</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.48329</td>
      <td>0.34969</td>
      <td>-0.18120</td>
      <td>0.47222</td>
      <td>0.35982</td>
      <td>0.11582</td>
      <td>0.42976</td>
      <td>0.36592</td>
      <td>-0.19269</td>
      <td>0.42370</td>
      <td>...</td>
      <td>-0.12438</td>
      <td>0.50648</td>
      <td>0.64716</td>
      <td>-0.12438</td>
      <td>0.50223</td>
      <td>0.76044</td>
      <td>-0.12098</td>
      <td>0.47898</td>
      <td>0.71577</td>
      <td>0.21227</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.48224</td>
      <td>0.35569</td>
      <td>-0.17470</td>
      <td>0.47194</td>
      <td>0.36679</td>
      <td>0.12608</td>
      <td>0.42833</td>
      <td>0.37105</td>
      <td>-0.18433</td>
      <td>0.43003</td>
      <td>...</td>
      <td>-0.18788</td>
      <td>0.50549</td>
      <td>0.64687</td>
      <td>-0.18788</td>
      <td>0.50232</td>
      <td>0.75976</td>
      <td>-0.20807</td>
      <td>0.47893</td>
      <td>0.71560</td>
      <td>0.16952</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>238</th>
      <td>0.51998</td>
      <td>0.29825</td>
      <td>-0.19912</td>
      <td>0.49644</td>
      <td>0.29599</td>
      <td>0.11549</td>
      <td>0.47383</td>
      <td>0.38823</td>
      <td>-0.12800</td>
      <td>0.47105</td>
      <td>...</td>
      <td>-0.05260</td>
      <td>0.50272</td>
      <td>0.62798</td>
      <td>-0.05260</td>
      <td>0.50739</td>
      <td>0.75499</td>
      <td>0.01363</td>
      <td>0.48126</td>
      <td>0.71285</td>
      <td>0.33462</td>
    </tr>
    <tr>
      <th>239</th>
      <td>0.51997</td>
      <td>0.29801</td>
      <td>-0.19626</td>
      <td>0.49628</td>
      <td>0.29616</td>
      <td>0.11543</td>
      <td>0.47376</td>
      <td>0.38757</td>
      <td>-0.12464</td>
      <td>0.47091</td>
      <td>...</td>
      <td>-0.05338</td>
      <td>0.50254</td>
      <td>0.62719</td>
      <td>-0.05338</td>
      <td>0.50734</td>
      <td>0.75419</td>
      <td>0.00899</td>
      <td>0.48159</td>
      <td>0.71283</td>
      <td>0.33912</td>
    </tr>
    <tr>
      <th>240</th>
      <td>0.51993</td>
      <td>0.29754</td>
      <td>-0.19662</td>
      <td>0.49620</td>
      <td>0.29626</td>
      <td>0.11509</td>
      <td>0.47366</td>
      <td>0.38615</td>
      <td>-0.12529</td>
      <td>0.47091</td>
      <td>...</td>
      <td>-0.05570</td>
      <td>0.50240</td>
      <td>0.62650</td>
      <td>-0.05570</td>
      <td>0.50731</td>
      <td>0.75289</td>
      <td>0.00447</td>
      <td>0.48187</td>
      <td>0.71280</td>
      <td>0.33894</td>
    </tr>
    <tr>
      <th>241</th>
      <td>0.52009</td>
      <td>0.29763</td>
      <td>-0.19867</td>
      <td>0.49629</td>
      <td>0.29633</td>
      <td>0.11232</td>
      <td>0.47389</td>
      <td>0.38604</td>
      <td>-0.13092</td>
      <td>0.47084</td>
      <td>...</td>
      <td>-0.05244</td>
      <td>0.50229</td>
      <td>0.62723</td>
      <td>-0.05244</td>
      <td>0.50727</td>
      <td>0.75332</td>
      <td>0.01843</td>
      <td>0.48255</td>
      <td>0.71336</td>
      <td>0.33933</td>
    </tr>
    <tr>
      <th>242</th>
      <td>0.51997</td>
      <td>0.29772</td>
      <td>-0.19929</td>
      <td>0.49651</td>
      <td>0.29639</td>
      <td>0.11204</td>
      <td>0.47386</td>
      <td>0.38618</td>
      <td>-0.13145</td>
      <td>0.46882</td>
      <td>...</td>
      <td>-0.05268</td>
      <td>0.50218</td>
      <td>0.62733</td>
      <td>-0.05268</td>
      <td>0.50726</td>
      <td>0.75362</td>
      <td>0.01411</td>
      <td>0.48328</td>
      <td>0.71375</td>
      <td>0.33952</td>
    </tr>
  </tbody>
</table>
<p>243 rows × 36 columns</p>
</div>




```python
sqaut_bad_45_2 = pd.read_csv('datacsv\\sqaut_bad_45_2.csv')
sqaut_bad_45_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50583</td>
      <td>0.32114</td>
      <td>-0.25854</td>
      <td>0.46809</td>
      <td>0.33434</td>
      <td>0.02495</td>
      <td>0.43230</td>
      <td>0.36066</td>
      <td>-0.24937</td>
      <td>0.42515</td>
      <td>...</td>
      <td>-0.12713</td>
      <td>0.51213</td>
      <td>0.62936</td>
      <td>-0.12713</td>
      <td>0.52000</td>
      <td>0.75574</td>
      <td>-0.11326</td>
      <td>0.45572</td>
      <td>0.70607</td>
      <td>0.47121</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50712</td>
      <td>0.32462</td>
      <td>-0.24413</td>
      <td>0.46739</td>
      <td>0.33718</td>
      <td>0.02743</td>
      <td>0.43393</td>
      <td>0.36645</td>
      <td>-0.23534</td>
      <td>0.41294</td>
      <td>...</td>
      <td>-0.15915</td>
      <td>0.51255</td>
      <td>0.62940</td>
      <td>-0.15915</td>
      <td>0.52006</td>
      <td>0.75401</td>
      <td>-0.16626</td>
      <td>0.45590</td>
      <td>0.70402</td>
      <td>0.45224</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50785</td>
      <td>0.33060</td>
      <td>-0.17777</td>
      <td>0.46475</td>
      <td>0.34724</td>
      <td>0.07285</td>
      <td>0.43824</td>
      <td>0.37088</td>
      <td>-0.19846</td>
      <td>0.41237</td>
      <td>...</td>
      <td>-0.29384</td>
      <td>0.51248</td>
      <td>0.62292</td>
      <td>-0.29384</td>
      <td>0.52011</td>
      <td>0.75014</td>
      <td>-0.31343</td>
      <td>0.45599</td>
      <td>0.70156</td>
      <td>0.40118</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50839</td>
      <td>0.33245</td>
      <td>-0.17028</td>
      <td>0.46344</td>
      <td>0.34978</td>
      <td>0.07747</td>
      <td>0.43863</td>
      <td>0.37136</td>
      <td>-0.18297</td>
      <td>0.40750</td>
      <td>...</td>
      <td>-0.28825</td>
      <td>0.51249</td>
      <td>0.62071</td>
      <td>-0.28825</td>
      <td>0.52008</td>
      <td>0.74872</td>
      <td>-0.30812</td>
      <td>0.45621</td>
      <td>0.70128</td>
      <td>0.37621</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50832</td>
      <td>0.34158</td>
      <td>-0.18341</td>
      <td>0.46176</td>
      <td>0.35514</td>
      <td>0.06143</td>
      <td>0.43911</td>
      <td>0.37620</td>
      <td>-0.18759</td>
      <td>0.40596</td>
      <td>...</td>
      <td>-0.30351</td>
      <td>0.51334</td>
      <td>0.62027</td>
      <td>-0.30351</td>
      <td>0.52007</td>
      <td>0.74808</td>
      <td>-0.29927</td>
      <td>0.45635</td>
      <td>0.70105</td>
      <td>0.36838</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>257</th>
      <td>0.53447</td>
      <td>0.30184</td>
      <td>-0.15473</td>
      <td>0.46657</td>
      <td>0.30493</td>
      <td>0.06674</td>
      <td>0.50898</td>
      <td>0.38265</td>
      <td>-0.11733</td>
      <td>0.44139</td>
      <td>...</td>
      <td>-0.07084</td>
      <td>0.50152</td>
      <td>0.61879</td>
      <td>-0.07084</td>
      <td>0.51840</td>
      <td>0.75144</td>
      <td>-0.00544</td>
      <td>0.45995</td>
      <td>0.70723</td>
      <td>0.33883</td>
    </tr>
    <tr>
      <th>258</th>
      <td>0.53430</td>
      <td>0.30191</td>
      <td>-0.15416</td>
      <td>0.46661</td>
      <td>0.30494</td>
      <td>0.06677</td>
      <td>0.50901</td>
      <td>0.38275</td>
      <td>-0.11699</td>
      <td>0.44158</td>
      <td>...</td>
      <td>-0.07186</td>
      <td>0.50149</td>
      <td>0.61856</td>
      <td>-0.07186</td>
      <td>0.51840</td>
      <td>0.75144</td>
      <td>-0.00758</td>
      <td>0.45995</td>
      <td>0.70720</td>
      <td>0.34064</td>
    </tr>
    <tr>
      <th>259</th>
      <td>0.53415</td>
      <td>0.30191</td>
      <td>-0.15367</td>
      <td>0.46664</td>
      <td>0.30494</td>
      <td>0.06713</td>
      <td>0.50960</td>
      <td>0.38274</td>
      <td>-0.11858</td>
      <td>0.44185</td>
      <td>...</td>
      <td>-0.07106</td>
      <td>0.50124</td>
      <td>0.61803</td>
      <td>-0.07106</td>
      <td>0.51828</td>
      <td>0.75129</td>
      <td>-0.00419</td>
      <td>0.45995</td>
      <td>0.70719</td>
      <td>0.33585</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.53405</td>
      <td>0.30229</td>
      <td>-0.15334</td>
      <td>0.46665</td>
      <td>0.30506</td>
      <td>0.06761</td>
      <td>0.50997</td>
      <td>0.38334</td>
      <td>-0.11795</td>
      <td>0.44206</td>
      <td>...</td>
      <td>-0.07282</td>
      <td>0.50113</td>
      <td>0.61805</td>
      <td>-0.07282</td>
      <td>0.51827</td>
      <td>0.75150</td>
      <td>-0.00569</td>
      <td>0.46006</td>
      <td>0.70723</td>
      <td>0.33431</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.53396</td>
      <td>0.30237</td>
      <td>-0.15397</td>
      <td>0.46673</td>
      <td>0.30505</td>
      <td>0.06799</td>
      <td>0.50874</td>
      <td>0.38340</td>
      <td>-0.11857</td>
      <td>0.44264</td>
      <td>...</td>
      <td>-0.07253</td>
      <td>0.50083</td>
      <td>0.61778</td>
      <td>-0.07253</td>
      <td>0.51820</td>
      <td>0.75147</td>
      <td>-0.00499</td>
      <td>0.46004</td>
      <td>0.70720</td>
      <td>0.33477</td>
    </tr>
  </tbody>
</table>
<p>262 rows × 36 columns</p>
</div>




```python
sqaut_bad_60_2 = pd.read_csv('datacsv\\sqaut_bad_60_2.csv')
sqaut_bad_60_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53618</td>
      <td>0.30188</td>
      <td>-0.15433</td>
      <td>0.46707</td>
      <td>0.31140</td>
      <td>0.04478</td>
      <td>0.47714</td>
      <td>0.35509</td>
      <td>-0.20983</td>
      <td>0.42322</td>
      <td>...</td>
      <td>-0.05379</td>
      <td>0.52444</td>
      <td>0.64561</td>
      <td>-0.05379</td>
      <td>0.53485</td>
      <td>0.77515</td>
      <td>0.03242</td>
      <td>0.45534</td>
      <td>0.72823</td>
      <td>0.50216</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53588</td>
      <td>0.30291</td>
      <td>-0.14991</td>
      <td>0.46726</td>
      <td>0.31337</td>
      <td>0.04714</td>
      <td>0.47620</td>
      <td>0.35197</td>
      <td>-0.20863</td>
      <td>0.42122</td>
      <td>...</td>
      <td>-0.05132</td>
      <td>0.52495</td>
      <td>0.64560</td>
      <td>-0.05132</td>
      <td>0.53329</td>
      <td>0.77521</td>
      <td>0.06743</td>
      <td>0.45609</td>
      <td>0.72958</td>
      <td>0.40665</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53494</td>
      <td>0.30693</td>
      <td>-0.15534</td>
      <td>0.46569</td>
      <td>0.31744</td>
      <td>0.04065</td>
      <td>0.47598</td>
      <td>0.35395</td>
      <td>-0.18318</td>
      <td>0.41648</td>
      <td>...</td>
      <td>-0.06689</td>
      <td>0.52661</td>
      <td>0.64664</td>
      <td>-0.06689</td>
      <td>0.53332</td>
      <td>0.77614</td>
      <td>0.02749</td>
      <td>0.45631</td>
      <td>0.73048</td>
      <td>0.50037</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53429</td>
      <td>0.30889</td>
      <td>-0.15562</td>
      <td>0.46527</td>
      <td>0.31934</td>
      <td>0.04025</td>
      <td>0.47448</td>
      <td>0.35423</td>
      <td>-0.18558</td>
      <td>0.41485</td>
      <td>...</td>
      <td>-0.06733</td>
      <td>0.52756</td>
      <td>0.64764</td>
      <td>-0.06733</td>
      <td>0.53348</td>
      <td>0.77623</td>
      <td>0.02927</td>
      <td>0.45698</td>
      <td>0.73045</td>
      <td>0.50600</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.53324</td>
      <td>0.31463</td>
      <td>-0.16119</td>
      <td>0.46487</td>
      <td>0.32381</td>
      <td>0.04031</td>
      <td>0.47278</td>
      <td>0.35934</td>
      <td>-0.18623</td>
      <td>0.41350</td>
      <td>...</td>
      <td>-0.05528</td>
      <td>0.52858</td>
      <td>0.64914</td>
      <td>-0.05528</td>
      <td>0.53380</td>
      <td>0.77622</td>
      <td>0.04124</td>
      <td>0.45732</td>
      <td>0.73019</td>
      <td>0.53369</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>226</th>
      <td>0.53836</td>
      <td>0.29234</td>
      <td>-0.13800</td>
      <td>0.45986</td>
      <td>0.29976</td>
      <td>0.02975</td>
      <td>0.51745</td>
      <td>0.38080</td>
      <td>-0.12743</td>
      <td>0.43819</td>
      <td>...</td>
      <td>-0.01754</td>
      <td>0.51605</td>
      <td>0.63401</td>
      <td>-0.01754</td>
      <td>0.53169</td>
      <td>0.76743</td>
      <td>0.10234</td>
      <td>0.45589</td>
      <td>0.72767</td>
      <td>0.33914</td>
    </tr>
    <tr>
      <th>227</th>
      <td>0.53807</td>
      <td>0.29219</td>
      <td>-0.13907</td>
      <td>0.45890</td>
      <td>0.29979</td>
      <td>0.03056</td>
      <td>0.52066</td>
      <td>0.38082</td>
      <td>-0.13461</td>
      <td>0.43784</td>
      <td>...</td>
      <td>-0.01701</td>
      <td>0.51603</td>
      <td>0.63399</td>
      <td>-0.01701</td>
      <td>0.53155</td>
      <td>0.76673</td>
      <td>0.10297</td>
      <td>0.45583</td>
      <td>0.72741</td>
      <td>0.34355</td>
    </tr>
    <tr>
      <th>228</th>
      <td>0.53793</td>
      <td>0.29210</td>
      <td>-0.14163</td>
      <td>0.45823</td>
      <td>0.29981</td>
      <td>0.02600</td>
      <td>0.52216</td>
      <td>0.38093</td>
      <td>-0.14144</td>
      <td>0.43760</td>
      <td>...</td>
      <td>-0.01461</td>
      <td>0.51602</td>
      <td>0.63397</td>
      <td>-0.01461</td>
      <td>0.53143</td>
      <td>0.76620</td>
      <td>0.10677</td>
      <td>0.45571</td>
      <td>0.72709</td>
      <td>0.34975</td>
    </tr>
    <tr>
      <th>229</th>
      <td>0.53792</td>
      <td>0.29334</td>
      <td>-0.15039</td>
      <td>0.45829</td>
      <td>0.30105</td>
      <td>0.02455</td>
      <td>0.52160</td>
      <td>0.38097</td>
      <td>-0.14868</td>
      <td>0.43712</td>
      <td>...</td>
      <td>-0.01398</td>
      <td>0.51619</td>
      <td>0.63698</td>
      <td>-0.01398</td>
      <td>0.53149</td>
      <td>0.76748</td>
      <td>0.11520</td>
      <td>0.45566</td>
      <td>0.72836</td>
      <td>0.35134</td>
    </tr>
    <tr>
      <th>230</th>
      <td>0.53780</td>
      <td>0.29219</td>
      <td>-0.14506</td>
      <td>0.45833</td>
      <td>0.30028</td>
      <td>0.02672</td>
      <td>0.52220</td>
      <td>0.37985</td>
      <td>-0.13921</td>
      <td>0.43712</td>
      <td>...</td>
      <td>-0.01478</td>
      <td>0.51617</td>
      <td>0.63619</td>
      <td>-0.01478</td>
      <td>0.53151</td>
      <td>0.76706</td>
      <td>0.11407</td>
      <td>0.45563</td>
      <td>0.72787</td>
      <td>0.34673</td>
    </tr>
  </tbody>
</table>
<p>231 rows × 36 columns</p>
</div>




```python
sqaut_bad_90_2 = pd.read_csv('datacsv\\sqaut_bad_90_2.csv')
sqaut_bad_90_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54502</td>
      <td>0.37365</td>
      <td>-0.12784</td>
      <td>0.45137</td>
      <td>0.37806</td>
      <td>-0.10738</td>
      <td>0.54200</td>
      <td>0.38422</td>
      <td>-0.38039</td>
      <td>0.45384</td>
      <td>...</td>
      <td>-0.32270</td>
      <td>0.56225</td>
      <td>0.61658</td>
      <td>-0.32270</td>
      <td>0.56261</td>
      <td>0.73220</td>
      <td>-0.15190</td>
      <td>0.46025</td>
      <td>0.74200</td>
      <td>-0.15340</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54495</td>
      <td>0.37590</td>
      <td>-0.12995</td>
      <td>0.45137</td>
      <td>0.38013</td>
      <td>-0.10965</td>
      <td>0.54536</td>
      <td>0.39203</td>
      <td>-0.38914</td>
      <td>0.45153</td>
      <td>...</td>
      <td>-0.33553</td>
      <td>0.56232</td>
      <td>0.61646</td>
      <td>-0.33553</td>
      <td>0.56322</td>
      <td>0.73240</td>
      <td>-0.16283</td>
      <td>0.46025</td>
      <td>0.74190</td>
      <td>-0.16990</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54423</td>
      <td>0.37901</td>
      <td>-0.11346</td>
      <td>0.45135</td>
      <td>0.38378</td>
      <td>-0.09919</td>
      <td>0.55018</td>
      <td>0.40227</td>
      <td>-0.35862</td>
      <td>0.45069</td>
      <td>...</td>
      <td>-0.32815</td>
      <td>0.56293</td>
      <td>0.61791</td>
      <td>-0.32815</td>
      <td>0.56345</td>
      <td>0.73274</td>
      <td>-0.14255</td>
      <td>0.46023</td>
      <td>0.74199</td>
      <td>-0.15525</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54403</td>
      <td>0.38037</td>
      <td>-0.11606</td>
      <td>0.45140</td>
      <td>0.38530</td>
      <td>-0.10025</td>
      <td>0.55038</td>
      <td>0.40298</td>
      <td>-0.36522</td>
      <td>0.45082</td>
      <td>...</td>
      <td>-0.32772</td>
      <td>0.56359</td>
      <td>0.62039</td>
      <td>-0.32772</td>
      <td>0.56361</td>
      <td>0.73326</td>
      <td>-0.14226</td>
      <td>0.46021</td>
      <td>0.74226</td>
      <td>-0.15441</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54329</td>
      <td>0.38490</td>
      <td>-0.11337</td>
      <td>0.45162</td>
      <td>0.39045</td>
      <td>-0.09870</td>
      <td>0.55092</td>
      <td>0.40851</td>
      <td>-0.36555</td>
      <td>0.45087</td>
      <td>...</td>
      <td>-0.32165</td>
      <td>0.56492</td>
      <td>0.62396</td>
      <td>-0.32165</td>
      <td>0.56371</td>
      <td>0.73355</td>
      <td>-0.13462</td>
      <td>0.46021</td>
      <td>0.74239</td>
      <td>-0.15026</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>206</th>
      <td>0.54996</td>
      <td>0.30259</td>
      <td>-0.08435</td>
      <td>0.45603</td>
      <td>0.30161</td>
      <td>-0.13449</td>
      <td>0.56462</td>
      <td>0.40167</td>
      <td>-0.01749</td>
      <td>0.44080</td>
      <td>...</td>
      <td>0.10687</td>
      <td>0.54539</td>
      <td>0.63121</td>
      <td>0.10687</td>
      <td>0.56763</td>
      <td>0.74336</td>
      <td>0.33077</td>
      <td>0.46008</td>
      <td>0.74641</td>
      <td>0.20178</td>
    </tr>
    <tr>
      <th>207</th>
      <td>0.54994</td>
      <td>0.30247</td>
      <td>-0.07722</td>
      <td>0.45592</td>
      <td>0.30156</td>
      <td>-0.12963</td>
      <td>0.56339</td>
      <td>0.40224</td>
      <td>-0.01359</td>
      <td>0.44230</td>
      <td>...</td>
      <td>0.10530</td>
      <td>0.54542</td>
      <td>0.63116</td>
      <td>0.10530</td>
      <td>0.56642</td>
      <td>0.74180</td>
      <td>0.32529</td>
      <td>0.45994</td>
      <td>0.74640</td>
      <td>0.19499</td>
    </tr>
    <tr>
      <th>208</th>
      <td>0.54994</td>
      <td>0.30247</td>
      <td>-0.07479</td>
      <td>0.45588</td>
      <td>0.30153</td>
      <td>-0.12770</td>
      <td>0.56279</td>
      <td>0.40270</td>
      <td>-0.01199</td>
      <td>0.44321</td>
      <td>...</td>
      <td>0.10525</td>
      <td>0.54545</td>
      <td>0.63081</td>
      <td>0.10525</td>
      <td>0.56527</td>
      <td>0.74016</td>
      <td>0.32260</td>
      <td>0.45978</td>
      <td>0.74635</td>
      <td>0.18967</td>
    </tr>
    <tr>
      <th>209</th>
      <td>0.55001</td>
      <td>0.30245</td>
      <td>-0.10109</td>
      <td>0.45587</td>
      <td>0.30138</td>
      <td>-0.13873</td>
      <td>0.56294</td>
      <td>0.40314</td>
      <td>-0.02992</td>
      <td>0.44456</td>
      <td>...</td>
      <td>0.08070</td>
      <td>0.54548</td>
      <td>0.63026</td>
      <td>0.08070</td>
      <td>0.56470</td>
      <td>0.73949</td>
      <td>0.27863</td>
      <td>0.45957</td>
      <td>0.74655</td>
      <td>0.20096</td>
    </tr>
    <tr>
      <th>210</th>
      <td>0.55004</td>
      <td>0.30240</td>
      <td>-0.10940</td>
      <td>0.45587</td>
      <td>0.30124</td>
      <td>-0.14437</td>
      <td>0.56305</td>
      <td>0.40315</td>
      <td>-0.03610</td>
      <td>0.44467</td>
      <td>...</td>
      <td>0.07861</td>
      <td>0.54551</td>
      <td>0.62933</td>
      <td>0.07861</td>
      <td>0.56430</td>
      <td>0.73858</td>
      <td>0.27914</td>
      <td>0.45938</td>
      <td>0.74689</td>
      <td>0.20093</td>
    </tr>
  </tbody>
</table>
<p>211 rows × 36 columns</p>
</div>




```python
sqaut_bad_105_2 = pd.read_csv('datacsv\\sqaut_bad_105_2.csv')
sqaut_bad_105_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53373</td>
      <td>0.31130</td>
      <td>0.03113</td>
      <td>0.46931</td>
      <td>0.30873</td>
      <td>-0.17246</td>
      <td>0.57476</td>
      <td>0.34694</td>
      <td>-0.14196</td>
      <td>0.52441</td>
      <td>...</td>
      <td>0.11863</td>
      <td>0.53868</td>
      <td>0.62706</td>
      <td>0.11863</td>
      <td>0.54328</td>
      <td>0.73030</td>
      <td>0.32951</td>
      <td>0.46991</td>
      <td>0.77692</td>
      <td>0.10142</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53546</td>
      <td>0.31168</td>
      <td>0.04789</td>
      <td>0.46937</td>
      <td>0.30887</td>
      <td>-0.14454</td>
      <td>0.57465</td>
      <td>0.34958</td>
      <td>-0.11179</td>
      <td>0.52150</td>
      <td>...</td>
      <td>0.08965</td>
      <td>0.53770</td>
      <td>0.62390</td>
      <td>0.08965</td>
      <td>0.54308</td>
      <td>0.72990</td>
      <td>0.29164</td>
      <td>0.46986</td>
      <td>0.77485</td>
      <td>0.10143</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54010</td>
      <td>0.31635</td>
      <td>0.04285</td>
      <td>0.46928</td>
      <td>0.31460</td>
      <td>-0.13751</td>
      <td>0.58179</td>
      <td>0.35374</td>
      <td>-0.12048</td>
      <td>0.51697</td>
      <td>...</td>
      <td>0.09273</td>
      <td>0.53658</td>
      <td>0.62357</td>
      <td>0.09273</td>
      <td>0.54287</td>
      <td>0.72955</td>
      <td>0.29414</td>
      <td>0.46961</td>
      <td>0.77487</td>
      <td>0.09937</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54177</td>
      <td>0.31849</td>
      <td>0.03561</td>
      <td>0.46917</td>
      <td>0.31747</td>
      <td>-0.14132</td>
      <td>0.58481</td>
      <td>0.35514</td>
      <td>-0.12440</td>
      <td>0.51602</td>
      <td>...</td>
      <td>0.08488</td>
      <td>0.53651</td>
      <td>0.62363</td>
      <td>0.08488</td>
      <td>0.54288</td>
      <td>0.72931</td>
      <td>0.29740</td>
      <td>0.46948</td>
      <td>0.77489</td>
      <td>0.10006</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54200</td>
      <td>0.32298</td>
      <td>0.02839</td>
      <td>0.46909</td>
      <td>0.32317</td>
      <td>-0.13641</td>
      <td>0.58754</td>
      <td>0.35879</td>
      <td>-0.12565</td>
      <td>0.50933</td>
      <td>...</td>
      <td>0.08992</td>
      <td>0.53610</td>
      <td>0.62369</td>
      <td>0.08992</td>
      <td>0.54286</td>
      <td>0.72934</td>
      <td>0.29758</td>
      <td>0.46883</td>
      <td>0.77444</td>
      <td>0.10120</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>226</th>
      <td>0.53876</td>
      <td>0.30001</td>
      <td>0.06173</td>
      <td>0.46474</td>
      <td>0.28864</td>
      <td>-0.13806</td>
      <td>0.56087</td>
      <td>0.39021</td>
      <td>-0.03843</td>
      <td>0.49172</td>
      <td>...</td>
      <td>0.19607</td>
      <td>0.54109</td>
      <td>0.62038</td>
      <td>0.19607</td>
      <td>0.54423</td>
      <td>0.72932</td>
      <td>0.41891</td>
      <td>0.46896</td>
      <td>0.77173</td>
      <td>0.12789</td>
    </tr>
    <tr>
      <th>227</th>
      <td>0.53968</td>
      <td>0.29984</td>
      <td>0.06523</td>
      <td>0.46525</td>
      <td>0.28856</td>
      <td>-0.13795</td>
      <td>0.56213</td>
      <td>0.38959</td>
      <td>-0.03580</td>
      <td>0.49176</td>
      <td>...</td>
      <td>0.19470</td>
      <td>0.54123</td>
      <td>0.62037</td>
      <td>0.19470</td>
      <td>0.54425</td>
      <td>0.72929</td>
      <td>0.41488</td>
      <td>0.46935</td>
      <td>0.77170</td>
      <td>0.12547</td>
    </tr>
    <tr>
      <th>228</th>
      <td>0.54036</td>
      <td>0.29976</td>
      <td>0.06528</td>
      <td>0.46545</td>
      <td>0.28850</td>
      <td>-0.13709</td>
      <td>0.56285</td>
      <td>0.38923</td>
      <td>-0.03581</td>
      <td>0.49173</td>
      <td>...</td>
      <td>0.19518</td>
      <td>0.54131</td>
      <td>0.62037</td>
      <td>0.19518</td>
      <td>0.54426</td>
      <td>0.72929</td>
      <td>0.41361</td>
      <td>0.46955</td>
      <td>0.77171</td>
      <td>0.12208</td>
    </tr>
    <tr>
      <th>229</th>
      <td>0.54016</td>
      <td>0.30061</td>
      <td>0.06927</td>
      <td>0.46615</td>
      <td>0.28870</td>
      <td>-0.13955</td>
      <td>0.56288</td>
      <td>0.38957</td>
      <td>-0.03561</td>
      <td>0.49171</td>
      <td>...</td>
      <td>0.19378</td>
      <td>0.54089</td>
      <td>0.62067</td>
      <td>0.19378</td>
      <td>0.54415</td>
      <td>0.73049</td>
      <td>0.41344</td>
      <td>0.46902</td>
      <td>0.77270</td>
      <td>0.12304</td>
    </tr>
    <tr>
      <th>230</th>
      <td>0.54015</td>
      <td>0.30010</td>
      <td>0.06273</td>
      <td>0.46611</td>
      <td>0.28850</td>
      <td>-0.14561</td>
      <td>0.56287</td>
      <td>0.38923</td>
      <td>-0.04045</td>
      <td>0.49185</td>
      <td>...</td>
      <td>0.19935</td>
      <td>0.54091</td>
      <td>0.62067</td>
      <td>0.19935</td>
      <td>0.54404</td>
      <td>0.73043</td>
      <td>0.41935</td>
      <td>0.46893</td>
      <td>0.77269</td>
      <td>0.11981</td>
    </tr>
  </tbody>
</table>
<p>231 rows × 36 columns</p>
</div>




```python
sqaut_bad_135_2 = pd.read_csv('datacsv\\sqaut_bad_135_2.csv')
sqaut_bad_135_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53736</td>
      <td>0.33710</td>
      <td>0.01670</td>
      <td>0.49102</td>
      <td>0.32730</td>
      <td>-0.21744</td>
      <td>0.59038</td>
      <td>0.34460</td>
      <td>-0.11091</td>
      <td>0.55432</td>
      <td>...</td>
      <td>0.08257</td>
      <td>0.54160</td>
      <td>0.58992</td>
      <td>0.08257</td>
      <td>0.54109</td>
      <td>0.70530</td>
      <td>0.22164</td>
      <td>0.47936</td>
      <td>0.75034</td>
      <td>-0.07429</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53949</td>
      <td>0.33822</td>
      <td>0.02008</td>
      <td>0.49095</td>
      <td>0.32885</td>
      <td>-0.19698</td>
      <td>0.59220</td>
      <td>0.34547</td>
      <td>-0.12407</td>
      <td>0.55187</td>
      <td>...</td>
      <td>0.01599</td>
      <td>0.54151</td>
      <td>0.58731</td>
      <td>0.01599</td>
      <td>0.54114</td>
      <td>0.70476</td>
      <td>0.14048</td>
      <td>0.47934</td>
      <td>0.75014</td>
      <td>-0.14577</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54226</td>
      <td>0.34421</td>
      <td>0.02737</td>
      <td>0.49093</td>
      <td>0.33559</td>
      <td>-0.17537</td>
      <td>0.59287</td>
      <td>0.35107</td>
      <td>-0.13230</td>
      <td>0.54834</td>
      <td>...</td>
      <td>-0.06464</td>
      <td>0.54160</td>
      <td>0.58660</td>
      <td>-0.06464</td>
      <td>0.54128</td>
      <td>0.70469</td>
      <td>0.05471</td>
      <td>0.47934</td>
      <td>0.74854</td>
      <td>-0.21694</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54290</td>
      <td>0.34614</td>
      <td>0.01439</td>
      <td>0.49093</td>
      <td>0.33868</td>
      <td>-0.18923</td>
      <td>0.59357</td>
      <td>0.35190</td>
      <td>-0.14527</td>
      <td>0.54840</td>
      <td>...</td>
      <td>-0.04983</td>
      <td>0.54199</td>
      <td>0.58664</td>
      <td>-0.04983</td>
      <td>0.54141</td>
      <td>0.70469</td>
      <td>0.07762</td>
      <td>0.47940</td>
      <td>0.74722</td>
      <td>-0.21918</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54291</td>
      <td>0.35451</td>
      <td>0.00927</td>
      <td>0.49092</td>
      <td>0.34549</td>
      <td>-0.19175</td>
      <td>0.59472</td>
      <td>0.35794</td>
      <td>-0.14743</td>
      <td>0.54833</td>
      <td>...</td>
      <td>-0.06475</td>
      <td>0.54318</td>
      <td>0.58805</td>
      <td>-0.06475</td>
      <td>0.54167</td>
      <td>0.70534</td>
      <td>0.05754</td>
      <td>0.47965</td>
      <td>0.74730</td>
      <td>-0.16400</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>257</th>
      <td>0.53405</td>
      <td>0.30458</td>
      <td>0.06651</td>
      <td>0.46901</td>
      <td>0.30233</td>
      <td>-0.14861</td>
      <td>0.55714</td>
      <td>0.39040</td>
      <td>-0.00792</td>
      <td>0.48431</td>
      <td>...</td>
      <td>0.22980</td>
      <td>0.53882</td>
      <td>0.60299</td>
      <td>0.22980</td>
      <td>0.54272</td>
      <td>0.70834</td>
      <td>0.40964</td>
      <td>0.48143</td>
      <td>0.75663</td>
      <td>0.04660</td>
    </tr>
    <tr>
      <th>258</th>
      <td>0.53401</td>
      <td>0.30459</td>
      <td>0.06633</td>
      <td>0.46914</td>
      <td>0.30233</td>
      <td>-0.14836</td>
      <td>0.55712</td>
      <td>0.39038</td>
      <td>-0.00722</td>
      <td>0.48404</td>
      <td>...</td>
      <td>0.22858</td>
      <td>0.53879</td>
      <td>0.60312</td>
      <td>0.22858</td>
      <td>0.54272</td>
      <td>0.70834</td>
      <td>0.40851</td>
      <td>0.48142</td>
      <td>0.75678</td>
      <td>0.04640</td>
    </tr>
    <tr>
      <th>259</th>
      <td>0.53402</td>
      <td>0.30460</td>
      <td>0.06584</td>
      <td>0.46919</td>
      <td>0.30234</td>
      <td>-0.14834</td>
      <td>0.55719</td>
      <td>0.39040</td>
      <td>-0.00805</td>
      <td>0.48436</td>
      <td>...</td>
      <td>0.22791</td>
      <td>0.53883</td>
      <td>0.60335</td>
      <td>0.22791</td>
      <td>0.54280</td>
      <td>0.70834</td>
      <td>0.40985</td>
      <td>0.48143</td>
      <td>0.75674</td>
      <td>0.05030</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.53402</td>
      <td>0.30499</td>
      <td>0.06524</td>
      <td>0.46923</td>
      <td>0.30257</td>
      <td>-0.15109</td>
      <td>0.55746</td>
      <td>0.39088</td>
      <td>-0.00924</td>
      <td>0.48437</td>
      <td>...</td>
      <td>0.23201</td>
      <td>0.53894</td>
      <td>0.60382</td>
      <td>0.23201</td>
      <td>0.54281</td>
      <td>0.70837</td>
      <td>0.41626</td>
      <td>0.48141</td>
      <td>0.75712</td>
      <td>0.05155</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.53403</td>
      <td>0.30501</td>
      <td>0.06442</td>
      <td>0.46922</td>
      <td>0.30266</td>
      <td>-0.15048</td>
      <td>0.55748</td>
      <td>0.39091</td>
      <td>-0.00929</td>
      <td>0.48427</td>
      <td>...</td>
      <td>0.23070</td>
      <td>0.53901</td>
      <td>0.60392</td>
      <td>0.23070</td>
      <td>0.54291</td>
      <td>0.70837</td>
      <td>0.41408</td>
      <td>0.48149</td>
      <td>0.75708</td>
      <td>0.05318</td>
    </tr>
  </tbody>
</table>
<p>262 rows × 36 columns</p>
</div>




```python
sqaut_bad_155_2 = pd.read_csv('datacsv\\sqaut_bad_155_2.csv')
sqaut_bad_155_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53659</td>
      <td>0.35584</td>
      <td>0.12229</td>
      <td>0.51299</td>
      <td>0.33892</td>
      <td>-0.19044</td>
      <td>0.58016</td>
      <td>0.35701</td>
      <td>0.16701</td>
      <td>0.56893</td>
      <td>...</td>
      <td>0.11284</td>
      <td>0.53481</td>
      <td>0.59602</td>
      <td>0.11284</td>
      <td>0.52740</td>
      <td>0.70005</td>
      <td>0.26401</td>
      <td>0.49695</td>
      <td>0.76344</td>
      <td>-0.12581</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53676</td>
      <td>0.35688</td>
      <td>0.12348</td>
      <td>0.51311</td>
      <td>0.34345</td>
      <td>-0.16639</td>
      <td>0.57640</td>
      <td>0.35786</td>
      <td>0.18304</td>
      <td>0.56946</td>
      <td>...</td>
      <td>0.10641</td>
      <td>0.53499</td>
      <td>0.59599</td>
      <td>0.10641</td>
      <td>0.52613</td>
      <td>0.70032</td>
      <td>0.23080</td>
      <td>0.49734</td>
      <td>0.76235</td>
      <td>-0.17008</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53914</td>
      <td>0.36206</td>
      <td>0.12467</td>
      <td>0.51311</td>
      <td>0.34935</td>
      <td>-0.15023</td>
      <td>0.57650</td>
      <td>0.36525</td>
      <td>0.17973</td>
      <td>0.56938</td>
      <td>...</td>
      <td>0.07283</td>
      <td>0.53585</td>
      <td>0.59670</td>
      <td>0.07283</td>
      <td>0.52548</td>
      <td>0.70075</td>
      <td>0.18769</td>
      <td>0.49746</td>
      <td>0.76168</td>
      <td>-0.17031</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53903</td>
      <td>0.36282</td>
      <td>0.12435</td>
      <td>0.51321</td>
      <td>0.35202</td>
      <td>-0.16069</td>
      <td>0.57380</td>
      <td>0.36644</td>
      <td>0.18688</td>
      <td>0.56996</td>
      <td>...</td>
      <td>0.07973</td>
      <td>0.53622</td>
      <td>0.59753</td>
      <td>0.07973</td>
      <td>0.52494</td>
      <td>0.70120</td>
      <td>0.20327</td>
      <td>0.49805</td>
      <td>0.76160</td>
      <td>-0.15767</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54059</td>
      <td>0.37198</td>
      <td>0.12496</td>
      <td>0.51335</td>
      <td>0.35796</td>
      <td>-0.14562</td>
      <td>0.57741</td>
      <td>0.38062</td>
      <td>0.15211</td>
      <td>0.56995</td>
      <td>...</td>
      <td>0.03502</td>
      <td>0.53785</td>
      <td>0.59747</td>
      <td>0.03502</td>
      <td>0.52566</td>
      <td>0.70093</td>
      <td>0.13848</td>
      <td>0.49885</td>
      <td>0.76155</td>
      <td>-0.15218</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>238</th>
      <td>0.50511</td>
      <td>0.29438</td>
      <td>0.12715</td>
      <td>0.48527</td>
      <td>0.29413</td>
      <td>-0.21435</td>
      <td>0.52377</td>
      <td>0.38720</td>
      <td>0.05086</td>
      <td>0.51568</td>
      <td>...</td>
      <td>0.29164</td>
      <td>0.52465</td>
      <td>0.61095</td>
      <td>0.29164</td>
      <td>0.52144</td>
      <td>0.71161</td>
      <td>0.46827</td>
      <td>0.49221</td>
      <td>0.75686</td>
      <td>-0.01711</td>
    </tr>
    <tr>
      <th>239</th>
      <td>0.50584</td>
      <td>0.29444</td>
      <td>0.12696</td>
      <td>0.48483</td>
      <td>0.29446</td>
      <td>-0.21359</td>
      <td>0.52393</td>
      <td>0.38765</td>
      <td>0.05240</td>
      <td>0.51077</td>
      <td>...</td>
      <td>0.28434</td>
      <td>0.52566</td>
      <td>0.61094</td>
      <td>0.28434</td>
      <td>0.52227</td>
      <td>0.71094</td>
      <td>0.45662</td>
      <td>0.49223</td>
      <td>0.75726</td>
      <td>-0.02105</td>
    </tr>
    <tr>
      <th>240</th>
      <td>0.50585</td>
      <td>0.29472</td>
      <td>0.12818</td>
      <td>0.48498</td>
      <td>0.29442</td>
      <td>-0.21331</td>
      <td>0.52408</td>
      <td>0.38780</td>
      <td>0.05649</td>
      <td>0.51194</td>
      <td>...</td>
      <td>0.28626</td>
      <td>0.52571</td>
      <td>0.61082</td>
      <td>0.28626</td>
      <td>0.52228</td>
      <td>0.70978</td>
      <td>0.45873</td>
      <td>0.49248</td>
      <td>0.75726</td>
      <td>-0.02362</td>
    </tr>
    <tr>
      <th>241</th>
      <td>0.50590</td>
      <td>0.29499</td>
      <td>0.12685</td>
      <td>0.48478</td>
      <td>0.29502</td>
      <td>-0.21611</td>
      <td>0.52425</td>
      <td>0.38792</td>
      <td>0.05260</td>
      <td>0.51233</td>
      <td>...</td>
      <td>0.29558</td>
      <td>0.52574</td>
      <td>0.61074</td>
      <td>0.29558</td>
      <td>0.52264</td>
      <td>0.70979</td>
      <td>0.47632</td>
      <td>0.49279</td>
      <td>0.75761</td>
      <td>-0.02024</td>
    </tr>
    <tr>
      <th>242</th>
      <td>0.50591</td>
      <td>0.29506</td>
      <td>0.12680</td>
      <td>0.48481</td>
      <td>0.29511</td>
      <td>-0.21718</td>
      <td>0.52435</td>
      <td>0.38787</td>
      <td>0.05308</td>
      <td>0.51329</td>
      <td>...</td>
      <td>0.30032</td>
      <td>0.52572</td>
      <td>0.61041</td>
      <td>0.30032</td>
      <td>0.52309</td>
      <td>0.70962</td>
      <td>0.48338</td>
      <td>0.49312</td>
      <td>0.75781</td>
      <td>-0.02134</td>
    </tr>
  </tbody>
</table>
<p>243 rows × 36 columns</p>
</div>




```python
sqaut_bad_180_2 = pd.read_csv('datacsv\\sqaut_bad_180_2.csv')
sqaut_bad_180_2
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50747</td>
      <td>0.30907</td>
      <td>0.13958</td>
      <td>0.50444</td>
      <td>0.30688</td>
      <td>-0.19580</td>
      <td>0.54351</td>
      <td>0.34439</td>
      <td>0.12364</td>
      <td>0.56093</td>
      <td>...</td>
      <td>0.12533</td>
      <td>0.50766</td>
      <td>0.62954</td>
      <td>0.12533</td>
      <td>0.50236</td>
      <td>0.75101</td>
      <td>0.16586</td>
      <td>0.50254</td>
      <td>0.76612</td>
      <td>0.00853</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50820</td>
      <td>0.30897</td>
      <td>0.12209</td>
      <td>0.50391</td>
      <td>0.30740</td>
      <td>-0.20493</td>
      <td>0.53204</td>
      <td>0.36590</td>
      <td>0.09265</td>
      <td>0.56092</td>
      <td>...</td>
      <td>0.15048</td>
      <td>0.50775</td>
      <td>0.62958</td>
      <td>0.15048</td>
      <td>0.50424</td>
      <td>0.75041</td>
      <td>0.22515</td>
      <td>0.50343</td>
      <td>0.76605</td>
      <td>0.06698</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50865</td>
      <td>0.31151</td>
      <td>0.12225</td>
      <td>0.50403</td>
      <td>0.31155</td>
      <td>-0.20628</td>
      <td>0.53459</td>
      <td>0.36133</td>
      <td>0.09912</td>
      <td>0.56522</td>
      <td>...</td>
      <td>0.14639</td>
      <td>0.50674</td>
      <td>0.63174</td>
      <td>0.14639</td>
      <td>0.50506</td>
      <td>0.75052</td>
      <td>0.21011</td>
      <td>0.50384</td>
      <td>0.76606</td>
      <td>0.06585</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50914</td>
      <td>0.31218</td>
      <td>0.11793</td>
      <td>0.50410</td>
      <td>0.31376</td>
      <td>-0.21138</td>
      <td>0.53753</td>
      <td>0.35944</td>
      <td>0.09098</td>
      <td>0.56694</td>
      <td>...</td>
      <td>0.15452</td>
      <td>0.50643</td>
      <td>0.63277</td>
      <td>0.15452</td>
      <td>0.50516</td>
      <td>0.75052</td>
      <td>0.22509</td>
      <td>0.50394</td>
      <td>0.76606</td>
      <td>0.08371</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50946</td>
      <td>0.31664</td>
      <td>0.11722</td>
      <td>0.50597</td>
      <td>0.32010</td>
      <td>-0.20905</td>
      <td>0.53793</td>
      <td>0.35862</td>
      <td>0.09426</td>
      <td>0.56918</td>
      <td>...</td>
      <td>0.14893</td>
      <td>0.50376</td>
      <td>0.63380</td>
      <td>0.14893</td>
      <td>0.50511</td>
      <td>0.75086</td>
      <td>0.21193</td>
      <td>0.50394</td>
      <td>0.76603</td>
      <td>0.08017</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.49237</td>
      <td>0.30182</td>
      <td>0.17191</td>
      <td>0.49078</td>
      <td>0.29006</td>
      <td>-0.18302</td>
      <td>0.49106</td>
      <td>0.38601</td>
      <td>0.17547</td>
      <td>0.49139</td>
      <td>...</td>
      <td>0.15429</td>
      <td>0.50922</td>
      <td>0.62386</td>
      <td>0.15429</td>
      <td>0.50181</td>
      <td>0.74757</td>
      <td>0.22629</td>
      <td>0.50107</td>
      <td>0.76160</td>
      <td>0.02831</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.49229</td>
      <td>0.30181</td>
      <td>0.16614</td>
      <td>0.49118</td>
      <td>0.29099</td>
      <td>-0.18309</td>
      <td>0.49168</td>
      <td>0.38829</td>
      <td>0.16840</td>
      <td>0.49374</td>
      <td>...</td>
      <td>0.16707</td>
      <td>0.50949</td>
      <td>0.62405</td>
      <td>0.16707</td>
      <td>0.50189</td>
      <td>0.74760</td>
      <td>0.24831</td>
      <td>0.50109</td>
      <td>0.76162</td>
      <td>0.05127</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.49220</td>
      <td>0.30142</td>
      <td>0.16453</td>
      <td>0.49124</td>
      <td>0.29132</td>
      <td>-0.18714</td>
      <td>0.49160</td>
      <td>0.38773</td>
      <td>0.17067</td>
      <td>0.49427</td>
      <td>...</td>
      <td>0.17120</td>
      <td>0.50989</td>
      <td>0.62438</td>
      <td>0.17120</td>
      <td>0.50196</td>
      <td>0.74754</td>
      <td>0.25175</td>
      <td>0.50111</td>
      <td>0.76155</td>
      <td>0.05229</td>
    </tr>
    <tr>
      <th>283</th>
      <td>0.49216</td>
      <td>0.30120</td>
      <td>0.16506</td>
      <td>0.49125</td>
      <td>0.29137</td>
      <td>-0.18876</td>
      <td>0.49126</td>
      <td>0.38729</td>
      <td>0.17427</td>
      <td>0.49401</td>
      <td>...</td>
      <td>0.17098</td>
      <td>0.51005</td>
      <td>0.62459</td>
      <td>0.17098</td>
      <td>0.50199</td>
      <td>0.74751</td>
      <td>0.24931</td>
      <td>0.50113</td>
      <td>0.76151</td>
      <td>0.04818</td>
    </tr>
    <tr>
      <th>284</th>
      <td>0.49212</td>
      <td>0.30164</td>
      <td>0.16610</td>
      <td>0.49147</td>
      <td>0.29184</td>
      <td>-0.18673</td>
      <td>0.49089</td>
      <td>0.38832</td>
      <td>0.17577</td>
      <td>0.49405</td>
      <td>...</td>
      <td>0.16900</td>
      <td>0.51004</td>
      <td>0.62478</td>
      <td>0.16900</td>
      <td>0.50163</td>
      <td>0.74765</td>
      <td>0.24423</td>
      <td>0.50112</td>
      <td>0.76174</td>
      <td>0.04301</td>
    </tr>
  </tbody>
</table>
<p>285 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand0_3 = pd.read_csv('datacsv\\sqaut_bad_hand0_3.csv')
sqaut_bad_hand0_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.48468</td>
      <td>0.41833</td>
      <td>-0.25338</td>
      <td>0.48901</td>
      <td>0.41308</td>
      <td>0.08991</td>
      <td>0.41924</td>
      <td>0.45977</td>
      <td>-0.31361</td>
      <td>0.43079</td>
      <td>...</td>
      <td>0.00594</td>
      <td>0.53931</td>
      <td>0.67848</td>
      <td>0.00594</td>
      <td>0.53619</td>
      <td>0.77686</td>
      <td>0.18404</td>
      <td>0.53549</td>
      <td>0.75222</td>
      <td>0.43093</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.48427</td>
      <td>0.42158</td>
      <td>-0.25742</td>
      <td>0.48979</td>
      <td>0.41666</td>
      <td>0.07759</td>
      <td>0.41925</td>
      <td>0.46014</td>
      <td>-0.31988</td>
      <td>0.43094</td>
      <td>...</td>
      <td>0.01243</td>
      <td>0.53867</td>
      <td>0.68112</td>
      <td>0.01243</td>
      <td>0.53586</td>
      <td>0.77740</td>
      <td>0.16100</td>
      <td>0.53549</td>
      <td>0.75359</td>
      <td>0.43029</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.48323</td>
      <td>0.42835</td>
      <td>-0.26893</td>
      <td>0.48972</td>
      <td>0.42345</td>
      <td>0.05758</td>
      <td>0.41716</td>
      <td>0.46256</td>
      <td>-0.34973</td>
      <td>0.43052</td>
      <td>...</td>
      <td>0.00054</td>
      <td>0.53878</td>
      <td>0.68352</td>
      <td>0.00054</td>
      <td>0.53566</td>
      <td>0.77833</td>
      <td>0.12885</td>
      <td>0.53548</td>
      <td>0.75417</td>
      <td>0.41608</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.48301</td>
      <td>0.43152</td>
      <td>-0.27545</td>
      <td>0.48916</td>
      <td>0.42623</td>
      <td>0.04467</td>
      <td>0.41723</td>
      <td>0.46404</td>
      <td>-0.35182</td>
      <td>0.42915</td>
      <td>...</td>
      <td>-0.00350</td>
      <td>0.53919</td>
      <td>0.68373</td>
      <td>-0.00350</td>
      <td>0.53583</td>
      <td>0.77870</td>
      <td>0.12027</td>
      <td>0.53548</td>
      <td>0.75398</td>
      <td>0.41884</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.48332</td>
      <td>0.44067</td>
      <td>-0.30039</td>
      <td>0.48485</td>
      <td>0.43601</td>
      <td>0.01021</td>
      <td>0.41613</td>
      <td>0.46765</td>
      <td>-0.38551</td>
      <td>0.42343</td>
      <td>...</td>
      <td>-0.00571</td>
      <td>0.53904</td>
      <td>0.68387</td>
      <td>-0.00571</td>
      <td>0.53613</td>
      <td>0.77907</td>
      <td>0.12909</td>
      <td>0.53531</td>
      <td>0.75261</td>
      <td>0.40894</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>258</th>
      <td>0.53173</td>
      <td>0.36563</td>
      <td>-0.23482</td>
      <td>0.52498</td>
      <td>0.37003</td>
      <td>0.05399</td>
      <td>0.52866</td>
      <td>0.45965</td>
      <td>-0.25261</td>
      <td>0.52091</td>
      <td>...</td>
      <td>-0.01790</td>
      <td>0.52768</td>
      <td>0.66224</td>
      <td>-0.01790</td>
      <td>0.53736</td>
      <td>0.78490</td>
      <td>0.06635</td>
      <td>0.54419</td>
      <td>0.76573</td>
      <td>0.24236</td>
    </tr>
    <tr>
      <th>259</th>
      <td>0.53181</td>
      <td>0.36547</td>
      <td>-0.23776</td>
      <td>0.52512</td>
      <td>0.36982</td>
      <td>0.05389</td>
      <td>0.52869</td>
      <td>0.45973</td>
      <td>-0.25512</td>
      <td>0.52099</td>
      <td>...</td>
      <td>-0.01786</td>
      <td>0.52881</td>
      <td>0.66166</td>
      <td>-0.01786</td>
      <td>0.53734</td>
      <td>0.78488</td>
      <td>0.06694</td>
      <td>0.54408</td>
      <td>0.76553</td>
      <td>0.24348</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.53179</td>
      <td>0.36433</td>
      <td>-0.23765</td>
      <td>0.52590</td>
      <td>0.36873</td>
      <td>0.05598</td>
      <td>0.52865</td>
      <td>0.45921</td>
      <td>-0.25423</td>
      <td>0.52147</td>
      <td>...</td>
      <td>-0.01711</td>
      <td>0.52879</td>
      <td>0.66110</td>
      <td>-0.01711</td>
      <td>0.53693</td>
      <td>0.78397</td>
      <td>0.06982</td>
      <td>0.54406</td>
      <td>0.76423</td>
      <td>0.24563</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.53178</td>
      <td>0.36443</td>
      <td>-0.23767</td>
      <td>0.52592</td>
      <td>0.36875</td>
      <td>0.05594</td>
      <td>0.52854</td>
      <td>0.45926</td>
      <td>-0.25381</td>
      <td>0.52149</td>
      <td>...</td>
      <td>-0.01708</td>
      <td>0.52927</td>
      <td>0.66117</td>
      <td>-0.01708</td>
      <td>0.53696</td>
      <td>0.78414</td>
      <td>0.06985</td>
      <td>0.54374</td>
      <td>0.76412</td>
      <td>0.24597</td>
    </tr>
    <tr>
      <th>262</th>
      <td>0.53177</td>
      <td>0.36454</td>
      <td>-0.23788</td>
      <td>0.52669</td>
      <td>0.36884</td>
      <td>0.05704</td>
      <td>0.52852</td>
      <td>0.45928</td>
      <td>-0.25393</td>
      <td>0.52257</td>
      <td>...</td>
      <td>-0.01716</td>
      <td>0.52930</td>
      <td>0.66118</td>
      <td>-0.01716</td>
      <td>0.53694</td>
      <td>0.78416</td>
      <td>0.06967</td>
      <td>0.54373</td>
      <td>0.76379</td>
      <td>0.24784</td>
    </tr>
  </tbody>
</table>
<p>263 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand25_3 = pd.read_csv('datacsv\\sqaut_bad_hand25_3.csv')
sqaut_bad_hand25_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.48379</td>
      <td>0.31853</td>
      <td>-0.28983</td>
      <td>0.46695</td>
      <td>0.31521</td>
      <td>0.07193</td>
      <td>0.43554</td>
      <td>0.38897</td>
      <td>-0.34209</td>
      <td>0.42968</td>
      <td>...</td>
      <td>-0.04456</td>
      <td>0.49630</td>
      <td>0.64231</td>
      <td>-0.04456</td>
      <td>0.49903</td>
      <td>0.76569</td>
      <td>0.08304</td>
      <td>0.48510</td>
      <td>0.70547</td>
      <td>0.51499</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.48379</td>
      <td>0.31951</td>
      <td>-0.29845</td>
      <td>0.46876</td>
      <td>0.31430</td>
      <td>0.07707</td>
      <td>0.43019</td>
      <td>0.38914</td>
      <td>-0.34349</td>
      <td>0.43011</td>
      <td>...</td>
      <td>-0.03467</td>
      <td>0.50153</td>
      <td>0.64059</td>
      <td>-0.03467</td>
      <td>0.49957</td>
      <td>0.76503</td>
      <td>0.08296</td>
      <td>0.48111</td>
      <td>0.70524</td>
      <td>0.55127</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.48065</td>
      <td>0.32491</td>
      <td>-0.30574</td>
      <td>0.46998</td>
      <td>0.31448</td>
      <td>0.07685</td>
      <td>0.41854</td>
      <td>0.38938</td>
      <td>-0.35261</td>
      <td>0.43005</td>
      <td>...</td>
      <td>-0.02583</td>
      <td>0.50799</td>
      <td>0.64052</td>
      <td>-0.02583</td>
      <td>0.50006</td>
      <td>0.76500</td>
      <td>0.08101</td>
      <td>0.47812</td>
      <td>0.70558</td>
      <td>0.57763</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.48004</td>
      <td>0.32610</td>
      <td>-0.30363</td>
      <td>0.47057</td>
      <td>0.31456</td>
      <td>0.07663</td>
      <td>0.41878</td>
      <td>0.38941</td>
      <td>-0.35153</td>
      <td>0.43033</td>
      <td>...</td>
      <td>-0.03716</td>
      <td>0.51068</td>
      <td>0.63969</td>
      <td>-0.03716</td>
      <td>0.50025</td>
      <td>0.76500</td>
      <td>0.05087</td>
      <td>0.47514</td>
      <td>0.70568</td>
      <td>0.57210</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.47945</td>
      <td>0.33076</td>
      <td>-0.31114</td>
      <td>0.46859</td>
      <td>0.31880</td>
      <td>0.05648</td>
      <td>0.42028</td>
      <td>0.38941</td>
      <td>-0.36448</td>
      <td>0.42783</td>
      <td>...</td>
      <td>-0.02746</td>
      <td>0.51392</td>
      <td>0.64016</td>
      <td>-0.02746</td>
      <td>0.50044</td>
      <td>0.76505</td>
      <td>0.07564</td>
      <td>0.47543</td>
      <td>0.70607</td>
      <td>0.59790</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>337</th>
      <td>0.50954</td>
      <td>0.28818</td>
      <td>-0.28988</td>
      <td>0.46738</td>
      <td>0.29600</td>
      <td>0.03807</td>
      <td>0.54990</td>
      <td>0.36869</td>
      <td>-0.30509</td>
      <td>0.48745</td>
      <td>...</td>
      <td>-0.04766</td>
      <td>0.50064</td>
      <td>0.63141</td>
      <td>-0.04766</td>
      <td>0.50390</td>
      <td>0.75619</td>
      <td>0.05016</td>
      <td>0.48616</td>
      <td>0.71380</td>
      <td>0.45097</td>
    </tr>
    <tr>
      <th>338</th>
      <td>0.50895</td>
      <td>0.28722</td>
      <td>-0.29462</td>
      <td>0.46752</td>
      <td>0.29486</td>
      <td>0.04139</td>
      <td>0.54986</td>
      <td>0.36769</td>
      <td>-0.30555</td>
      <td>0.48797</td>
      <td>...</td>
      <td>-0.04609</td>
      <td>0.49997</td>
      <td>0.63137</td>
      <td>-0.04609</td>
      <td>0.50386</td>
      <td>0.75652</td>
      <td>0.04798</td>
      <td>0.48605</td>
      <td>0.71500</td>
      <td>0.44749</td>
    </tr>
    <tr>
      <th>339</th>
      <td>0.50759</td>
      <td>0.28686</td>
      <td>-0.29620</td>
      <td>0.46768</td>
      <td>0.29221</td>
      <td>0.03512</td>
      <td>0.55118</td>
      <td>0.36339</td>
      <td>-0.30314</td>
      <td>0.49167</td>
      <td>...</td>
      <td>-0.03100</td>
      <td>0.49935</td>
      <td>0.63052</td>
      <td>-0.03100</td>
      <td>0.50396</td>
      <td>0.75650</td>
      <td>0.07014</td>
      <td>0.48595</td>
      <td>0.71486</td>
      <td>0.47943</td>
    </tr>
    <tr>
      <th>340</th>
      <td>0.50698</td>
      <td>0.28978</td>
      <td>-0.30818</td>
      <td>0.47046</td>
      <td>0.28876</td>
      <td>0.01721</td>
      <td>0.55137</td>
      <td>0.36428</td>
      <td>-0.30206</td>
      <td>0.49352</td>
      <td>...</td>
      <td>-0.01511</td>
      <td>0.49859</td>
      <td>0.62978</td>
      <td>-0.01511</td>
      <td>0.50420</td>
      <td>0.75622</td>
      <td>0.09286</td>
      <td>0.48572</td>
      <td>0.71309</td>
      <td>0.48778</td>
    </tr>
    <tr>
      <th>341</th>
      <td>0.50663</td>
      <td>0.29184</td>
      <td>-0.32024</td>
      <td>0.47217</td>
      <td>0.28804</td>
      <td>0.00193</td>
      <td>0.55163</td>
      <td>0.36525</td>
      <td>-0.30449</td>
      <td>0.49629</td>
      <td>...</td>
      <td>-0.01676</td>
      <td>0.49791</td>
      <td>0.62982</td>
      <td>-0.01676</td>
      <td>0.50420</td>
      <td>0.75630</td>
      <td>0.08719</td>
      <td>0.48556</td>
      <td>0.71140</td>
      <td>0.50227</td>
    </tr>
  </tbody>
</table>
<p>342 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand45_3 = pd.read_csv('datacsv\\sqaut_bad_hand45_3.csv')
sqaut_bad_hand45_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.51126</td>
      <td>0.30556</td>
      <td>-0.20358</td>
      <td>0.45348</td>
      <td>0.32164</td>
      <td>0.08629</td>
      <td>0.47218</td>
      <td>0.35868</td>
      <td>-0.35632</td>
      <td>0.39999</td>
      <td>...</td>
      <td>-0.19104</td>
      <td>0.51523</td>
      <td>0.63125</td>
      <td>-0.19104</td>
      <td>0.52386</td>
      <td>0.75165</td>
      <td>-0.07517</td>
      <td>0.45888</td>
      <td>0.70759</td>
      <td>0.48515</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.51083</td>
      <td>0.30830</td>
      <td>-0.21851</td>
      <td>0.45347</td>
      <td>0.32540</td>
      <td>0.08011</td>
      <td>0.45637</td>
      <td>0.35869</td>
      <td>-0.35122</td>
      <td>0.39925</td>
      <td>...</td>
      <td>-0.12915</td>
      <td>0.51646</td>
      <td>0.63124</td>
      <td>-0.12915</td>
      <td>0.52453</td>
      <td>0.75165</td>
      <td>0.00073</td>
      <td>0.45887</td>
      <td>0.70746</td>
      <td>0.50110</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50976</td>
      <td>0.31600</td>
      <td>-0.25530</td>
      <td>0.45353</td>
      <td>0.33129</td>
      <td>0.04694</td>
      <td>0.44626</td>
      <td>0.36189</td>
      <td>-0.36603</td>
      <td>0.39918</td>
      <td>...</td>
      <td>-0.10861</td>
      <td>0.51787</td>
      <td>0.63128</td>
      <td>-0.10861</td>
      <td>0.52470</td>
      <td>0.75179</td>
      <td>0.01663</td>
      <td>0.45884</td>
      <td>0.70728</td>
      <td>0.52210</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50848</td>
      <td>0.31873</td>
      <td>-0.27465</td>
      <td>0.45407</td>
      <td>0.33258</td>
      <td>0.03759</td>
      <td>0.44048</td>
      <td>0.36534</td>
      <td>-0.37262</td>
      <td>0.39933</td>
      <td>...</td>
      <td>-0.08776</td>
      <td>0.51847</td>
      <td>0.63134</td>
      <td>-0.08776</td>
      <td>0.52484</td>
      <td>0.75197</td>
      <td>0.03950</td>
      <td>0.45886</td>
      <td>0.70716</td>
      <td>0.53164</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50828</td>
      <td>0.32385</td>
      <td>-0.26999</td>
      <td>0.45266</td>
      <td>0.33976</td>
      <td>0.02569</td>
      <td>0.44267</td>
      <td>0.36554</td>
      <td>-0.37624</td>
      <td>0.39600</td>
      <td>...</td>
      <td>-0.11502</td>
      <td>0.51934</td>
      <td>0.63137</td>
      <td>-0.11502</td>
      <td>0.52494</td>
      <td>0.75106</td>
      <td>0.00465</td>
      <td>0.45871</td>
      <td>0.70584</td>
      <td>0.54001</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.53131</td>
      <td>0.30230</td>
      <td>-0.17786</td>
      <td>0.45982</td>
      <td>0.31022</td>
      <td>0.03595</td>
      <td>0.52882</td>
      <td>0.40522</td>
      <td>-0.20059</td>
      <td>0.45024</td>
      <td>...</td>
      <td>-0.07222</td>
      <td>0.50777</td>
      <td>0.63139</td>
      <td>-0.07222</td>
      <td>0.52280</td>
      <td>0.75556</td>
      <td>0.01016</td>
      <td>0.45713</td>
      <td>0.70729</td>
      <td>0.37846</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.53132</td>
      <td>0.30242</td>
      <td>-0.17768</td>
      <td>0.45982</td>
      <td>0.31027</td>
      <td>0.03532</td>
      <td>0.52905</td>
      <td>0.40524</td>
      <td>-0.20042</td>
      <td>0.45024</td>
      <td>...</td>
      <td>-0.07096</td>
      <td>0.50772</td>
      <td>0.63135</td>
      <td>-0.07096</td>
      <td>0.52280</td>
      <td>0.75559</td>
      <td>0.01412</td>
      <td>0.45713</td>
      <td>0.70725</td>
      <td>0.37944</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.53132</td>
      <td>0.30261</td>
      <td>-0.17412</td>
      <td>0.45983</td>
      <td>0.31030</td>
      <td>0.03617</td>
      <td>0.52907</td>
      <td>0.40523</td>
      <td>-0.19689</td>
      <td>0.45008</td>
      <td>...</td>
      <td>-0.07109</td>
      <td>0.50763</td>
      <td>0.63072</td>
      <td>-0.07109</td>
      <td>0.52278</td>
      <td>0.75559</td>
      <td>0.01390</td>
      <td>0.45708</td>
      <td>0.70727</td>
      <td>0.36208</td>
    </tr>
    <tr>
      <th>283</th>
      <td>0.53133</td>
      <td>0.30283</td>
      <td>-0.17303</td>
      <td>0.45984</td>
      <td>0.31031</td>
      <td>0.03636</td>
      <td>0.52909</td>
      <td>0.40523</td>
      <td>-0.19510</td>
      <td>0.45001</td>
      <td>...</td>
      <td>-0.07092</td>
      <td>0.50756</td>
      <td>0.63017</td>
      <td>-0.07092</td>
      <td>0.52276</td>
      <td>0.75558</td>
      <td>0.01400</td>
      <td>0.45702</td>
      <td>0.70733</td>
      <td>0.35710</td>
    </tr>
    <tr>
      <th>284</th>
      <td>0.53133</td>
      <td>0.30286</td>
      <td>-0.17182</td>
      <td>0.45984</td>
      <td>0.31032</td>
      <td>0.03699</td>
      <td>0.52918</td>
      <td>0.40515</td>
      <td>-0.19529</td>
      <td>0.44995</td>
      <td>...</td>
      <td>-0.07098</td>
      <td>0.50756</td>
      <td>0.62997</td>
      <td>-0.07098</td>
      <td>0.52273</td>
      <td>0.75551</td>
      <td>0.01437</td>
      <td>0.45700</td>
      <td>0.70739</td>
      <td>0.35459</td>
    </tr>
  </tbody>
</table>
<p>285 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand60_3 = pd.read_csv('datacsv\\sqaut_bad_hand60_3.csv')
sqaut_bad_hand60_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53941</td>
      <td>0.30407</td>
      <td>-0.16345</td>
      <td>0.45235</td>
      <td>0.30745</td>
      <td>-0.03270</td>
      <td>0.54668</td>
      <td>0.39892</td>
      <td>-0.16348</td>
      <td>0.42396</td>
      <td>...</td>
      <td>-0.02580</td>
      <td>0.51789</td>
      <td>0.63116</td>
      <td>-0.02580</td>
      <td>0.53335</td>
      <td>0.75019</td>
      <td>0.10720</td>
      <td>0.44417</td>
      <td>0.71818</td>
      <td>0.30633</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53941</td>
      <td>0.30372</td>
      <td>-0.15258</td>
      <td>0.45231</td>
      <td>0.30735</td>
      <td>-0.05233</td>
      <td>0.54667</td>
      <td>0.39727</td>
      <td>-0.14500</td>
      <td>0.42261</td>
      <td>...</td>
      <td>-0.01172</td>
      <td>0.51866</td>
      <td>0.63375</td>
      <td>-0.01172</td>
      <td>0.53335</td>
      <td>0.75040</td>
      <td>0.18477</td>
      <td>0.44413</td>
      <td>0.71817</td>
      <td>0.30267</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53948</td>
      <td>0.30370</td>
      <td>-0.14728</td>
      <td>0.45197</td>
      <td>0.30742</td>
      <td>-0.02496</td>
      <td>0.54665</td>
      <td>0.39634</td>
      <td>-0.17529</td>
      <td>0.42016</td>
      <td>...</td>
      <td>-0.00875</td>
      <td>0.51894</td>
      <td>0.63627</td>
      <td>-0.00875</td>
      <td>0.53336</td>
      <td>0.75070</td>
      <td>0.19291</td>
      <td>0.44405</td>
      <td>0.71800</td>
      <td>0.32235</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53950</td>
      <td>0.30366</td>
      <td>-0.14469</td>
      <td>0.45176</td>
      <td>0.30749</td>
      <td>-0.01413</td>
      <td>0.54660</td>
      <td>0.39565</td>
      <td>-0.18554</td>
      <td>0.41889</td>
      <td>...</td>
      <td>-0.01125</td>
      <td>0.51900</td>
      <td>0.63810</td>
      <td>-0.01125</td>
      <td>0.53339</td>
      <td>0.75101</td>
      <td>0.18534</td>
      <td>0.44387</td>
      <td>0.71803</td>
      <td>0.33200</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.53951</td>
      <td>0.30359</td>
      <td>-0.14720</td>
      <td>0.45121</td>
      <td>0.30762</td>
      <td>-0.00514</td>
      <td>0.54694</td>
      <td>0.39570</td>
      <td>-0.20550</td>
      <td>0.41596</td>
      <td>...</td>
      <td>-0.01072</td>
      <td>0.51899</td>
      <td>0.63933</td>
      <td>-0.01072</td>
      <td>0.53338</td>
      <td>0.75125</td>
      <td>0.18335</td>
      <td>0.44372</td>
      <td>0.71811</td>
      <td>0.34559</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>318</th>
      <td>0.53812</td>
      <td>0.29811</td>
      <td>-0.18304</td>
      <td>0.44868</td>
      <td>0.30130</td>
      <td>-0.09012</td>
      <td>0.54736</td>
      <td>0.39922</td>
      <td>-0.15219</td>
      <td>0.43942</td>
      <td>...</td>
      <td>-0.01725</td>
      <td>0.52106</td>
      <td>0.63358</td>
      <td>-0.01725</td>
      <td>0.53541</td>
      <td>0.75007</td>
      <td>0.14390</td>
      <td>0.44104</td>
      <td>0.72078</td>
      <td>0.36086</td>
    </tr>
    <tr>
      <th>319</th>
      <td>0.53831</td>
      <td>0.29821</td>
      <td>-0.18380</td>
      <td>0.44888</td>
      <td>0.30126</td>
      <td>-0.07078</td>
      <td>0.54801</td>
      <td>0.39924</td>
      <td>-0.15906</td>
      <td>0.44028</td>
      <td>...</td>
      <td>-0.01703</td>
      <td>0.52140</td>
      <td>0.63345</td>
      <td>-0.01703</td>
      <td>0.53542</td>
      <td>0.74995</td>
      <td>0.14075</td>
      <td>0.44105</td>
      <td>0.72058</td>
      <td>0.36190</td>
    </tr>
    <tr>
      <th>320</th>
      <td>0.53859</td>
      <td>0.29839</td>
      <td>-0.18141</td>
      <td>0.44908</td>
      <td>0.30145</td>
      <td>-0.06592</td>
      <td>0.54856</td>
      <td>0.39938</td>
      <td>-0.15527</td>
      <td>0.44235</td>
      <td>...</td>
      <td>-0.01533</td>
      <td>0.52150</td>
      <td>0.63334</td>
      <td>-0.01533</td>
      <td>0.53542</td>
      <td>0.74979</td>
      <td>0.13849</td>
      <td>0.44114</td>
      <td>0.72030</td>
      <td>0.35541</td>
    </tr>
    <tr>
      <th>321</th>
      <td>0.53861</td>
      <td>0.29837</td>
      <td>-0.17569</td>
      <td>0.44945</td>
      <td>0.30141</td>
      <td>-0.05371</td>
      <td>0.54862</td>
      <td>0.39947</td>
      <td>-0.15129</td>
      <td>0.44411</td>
      <td>...</td>
      <td>-0.01582</td>
      <td>0.52150</td>
      <td>0.63322</td>
      <td>-0.01582</td>
      <td>0.53532</td>
      <td>0.74979</td>
      <td>0.13084</td>
      <td>0.44128</td>
      <td>0.72007</td>
      <td>0.35433</td>
    </tr>
    <tr>
      <th>322</th>
      <td>0.53868</td>
      <td>0.29857</td>
      <td>-0.17419</td>
      <td>0.44949</td>
      <td>0.30162</td>
      <td>-0.05526</td>
      <td>0.54865</td>
      <td>0.39983</td>
      <td>-0.14879</td>
      <td>0.44483</td>
      <td>...</td>
      <td>-0.01289</td>
      <td>0.52157</td>
      <td>0.63323</td>
      <td>-0.01289</td>
      <td>0.53529</td>
      <td>0.74979</td>
      <td>0.13793</td>
      <td>0.44132</td>
      <td>0.72006</td>
      <td>0.35548</td>
    </tr>
  </tbody>
</table>
<p>323 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand90_3 = pd.read_csv('datacsv\\sqaut_bad_hand90_3.csv')
sqaut_bad_hand90_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54575</td>
      <td>0.30881</td>
      <td>-0.11866</td>
      <td>0.45203</td>
      <td>0.31012</td>
      <td>-0.17976</td>
      <td>0.56350</td>
      <td>0.40952</td>
      <td>-0.04851</td>
      <td>0.44116</td>
      <td>...</td>
      <td>0.09718</td>
      <td>0.54373</td>
      <td>0.62832</td>
      <td>0.09718</td>
      <td>0.56252</td>
      <td>0.73041</td>
      <td>0.33922</td>
      <td>0.45572</td>
      <td>0.74304</td>
      <td>0.22384</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54596</td>
      <td>0.30865</td>
      <td>-0.12582</td>
      <td>0.45203</td>
      <td>0.30917</td>
      <td>-0.17233</td>
      <td>0.56359</td>
      <td>0.40957</td>
      <td>-0.06003</td>
      <td>0.44062</td>
      <td>...</td>
      <td>0.09601</td>
      <td>0.54370</td>
      <td>0.62709</td>
      <td>0.09601</td>
      <td>0.56244</td>
      <td>0.73040</td>
      <td>0.33183</td>
      <td>0.45583</td>
      <td>0.74216</td>
      <td>0.23824</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54629</td>
      <td>0.30866</td>
      <td>-0.13109</td>
      <td>0.45205</td>
      <td>0.30860</td>
      <td>-0.17036</td>
      <td>0.56385</td>
      <td>0.40961</td>
      <td>-0.06639</td>
      <td>0.44023</td>
      <td>...</td>
      <td>0.09583</td>
      <td>0.54365</td>
      <td>0.62628</td>
      <td>0.09583</td>
      <td>0.56235</td>
      <td>0.73045</td>
      <td>0.32785</td>
      <td>0.45585</td>
      <td>0.74200</td>
      <td>0.23623</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54646</td>
      <td>0.30866</td>
      <td>-0.13184</td>
      <td>0.45207</td>
      <td>0.30833</td>
      <td>-0.16890</td>
      <td>0.56404</td>
      <td>0.40963</td>
      <td>-0.06740</td>
      <td>0.44000</td>
      <td>...</td>
      <td>0.09481</td>
      <td>0.54365</td>
      <td>0.62586</td>
      <td>0.09481</td>
      <td>0.56233</td>
      <td>0.73050</td>
      <td>0.32412</td>
      <td>0.45586</td>
      <td>0.74190</td>
      <td>0.23459</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54654</td>
      <td>0.30871</td>
      <td>-0.13187</td>
      <td>0.45200</td>
      <td>0.30819</td>
      <td>-0.16665</td>
      <td>0.56456</td>
      <td>0.40966</td>
      <td>-0.07049</td>
      <td>0.43938</td>
      <td>...</td>
      <td>0.08937</td>
      <td>0.54364</td>
      <td>0.62586</td>
      <td>0.08937</td>
      <td>0.56233</td>
      <td>0.73072</td>
      <td>0.32243</td>
      <td>0.45563</td>
      <td>0.74192</td>
      <td>0.23482</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>328</th>
      <td>0.54086</td>
      <td>0.30082</td>
      <td>-0.12360</td>
      <td>0.44890</td>
      <td>0.30041</td>
      <td>-0.13096</td>
      <td>0.55381</td>
      <td>0.39942</td>
      <td>-0.06188</td>
      <td>0.44602</td>
      <td>...</td>
      <td>0.07814</td>
      <td>0.53869</td>
      <td>0.62249</td>
      <td>0.07814</td>
      <td>0.56599</td>
      <td>0.73339</td>
      <td>0.27276</td>
      <td>0.45584</td>
      <td>0.74105</td>
      <td>0.23815</td>
    </tr>
    <tr>
      <th>329</th>
      <td>0.54146</td>
      <td>0.30014</td>
      <td>-0.11419</td>
      <td>0.44916</td>
      <td>0.29903</td>
      <td>-0.13118</td>
      <td>0.55399</td>
      <td>0.39529</td>
      <td>-0.04407</td>
      <td>0.44386</td>
      <td>...</td>
      <td>0.06675</td>
      <td>0.53911</td>
      <td>0.62230</td>
      <td>0.06675</td>
      <td>0.56600</td>
      <td>0.73334</td>
      <td>0.26208</td>
      <td>0.45584</td>
      <td>0.74102</td>
      <td>0.22811</td>
    </tr>
    <tr>
      <th>330</th>
      <td>0.54232</td>
      <td>0.29888</td>
      <td>-0.10438</td>
      <td>0.44937</td>
      <td>0.29667</td>
      <td>-0.12877</td>
      <td>0.55606</td>
      <td>0.39135</td>
      <td>-0.03819</td>
      <td>0.43962</td>
      <td>...</td>
      <td>0.06335</td>
      <td>0.53940</td>
      <td>0.62150</td>
      <td>0.06335</td>
      <td>0.56605</td>
      <td>0.73330</td>
      <td>0.26058</td>
      <td>0.45581</td>
      <td>0.74079</td>
      <td>0.22798</td>
    </tr>
    <tr>
      <th>331</th>
      <td>0.54298</td>
      <td>0.30013</td>
      <td>-0.09812</td>
      <td>0.44934</td>
      <td>0.29809</td>
      <td>-0.11743</td>
      <td>0.56052</td>
      <td>0.39191</td>
      <td>-0.03491</td>
      <td>0.43505</td>
      <td>...</td>
      <td>0.06118</td>
      <td>0.53965</td>
      <td>0.62191</td>
      <td>0.06118</td>
      <td>0.56585</td>
      <td>0.73357</td>
      <td>0.26829</td>
      <td>0.45569</td>
      <td>0.74139</td>
      <td>0.23752</td>
    </tr>
    <tr>
      <th>332</th>
      <td>0.54339</td>
      <td>0.30090</td>
      <td>-0.09212</td>
      <td>0.44931</td>
      <td>0.29871</td>
      <td>-0.11016</td>
      <td>0.56416</td>
      <td>0.38877</td>
      <td>-0.02568</td>
      <td>0.43118</td>
      <td>...</td>
      <td>0.06011</td>
      <td>0.53979</td>
      <td>0.62193</td>
      <td>0.06011</td>
      <td>0.56547</td>
      <td>0.73398</td>
      <td>0.26533</td>
      <td>0.45567</td>
      <td>0.74142</td>
      <td>0.23726</td>
    </tr>
  </tbody>
</table>
<p>333 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand105_3 = pd.read_csv('datacsv\\sqaut_bad_hand105_3.csv')
sqaut_bad_hand105_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54786</td>
      <td>0.30965</td>
      <td>0.01472</td>
      <td>0.46204</td>
      <td>0.30151</td>
      <td>-0.13056</td>
      <td>0.57652</td>
      <td>0.39387</td>
      <td>0.07008</td>
      <td>0.45426</td>
      <td>...</td>
      <td>0.10643</td>
      <td>0.54312</td>
      <td>0.62129</td>
      <td>0.10643</td>
      <td>0.55594</td>
      <td>0.71818</td>
      <td>0.32314</td>
      <td>0.46911</td>
      <td>0.75530</td>
      <td>0.12253</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54787</td>
      <td>0.30913</td>
      <td>0.00972</td>
      <td>0.46206</td>
      <td>0.30109</td>
      <td>-0.14161</td>
      <td>0.57652</td>
      <td>0.39242</td>
      <td>0.07012</td>
      <td>0.45402</td>
      <td>...</td>
      <td>0.14627</td>
      <td>0.54306</td>
      <td>0.62114</td>
      <td>0.14627</td>
      <td>0.55575</td>
      <td>0.71855</td>
      <td>0.35253</td>
      <td>0.46861</td>
      <td>0.75532</td>
      <td>0.11013</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54787</td>
      <td>0.30820</td>
      <td>0.00799</td>
      <td>0.46206</td>
      <td>0.30078</td>
      <td>-0.14305</td>
      <td>0.57722</td>
      <td>0.38681</td>
      <td>0.06982</td>
      <td>0.45349</td>
      <td>...</td>
      <td>0.15737</td>
      <td>0.54306</td>
      <td>0.62113</td>
      <td>0.15737</td>
      <td>0.55577</td>
      <td>0.71903</td>
      <td>0.36769</td>
      <td>0.46831</td>
      <td>0.75531</td>
      <td>0.11704</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54788</td>
      <td>0.30762</td>
      <td>0.00653</td>
      <td>0.46206</td>
      <td>0.30052</td>
      <td>-0.14337</td>
      <td>0.57762</td>
      <td>0.38464</td>
      <td>0.06910</td>
      <td>0.45309</td>
      <td>...</td>
      <td>0.15777</td>
      <td>0.54306</td>
      <td>0.62106</td>
      <td>0.15777</td>
      <td>0.55579</td>
      <td>0.71930</td>
      <td>0.36810</td>
      <td>0.46811</td>
      <td>0.75529</td>
      <td>0.11938</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54807</td>
      <td>0.30746</td>
      <td>-0.00020</td>
      <td>0.46212</td>
      <td>0.30004</td>
      <td>-0.14349</td>
      <td>0.58005</td>
      <td>0.38296</td>
      <td>0.05767</td>
      <td>0.45300</td>
      <td>...</td>
      <td>0.15527</td>
      <td>0.54336</td>
      <td>0.62064</td>
      <td>0.15527</td>
      <td>0.55585</td>
      <td>0.71952</td>
      <td>0.37061</td>
      <td>0.46794</td>
      <td>0.75544</td>
      <td>0.11943</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>318</th>
      <td>0.55123</td>
      <td>0.30209</td>
      <td>-0.01332</td>
      <td>0.46499</td>
      <td>0.29744</td>
      <td>-0.15629</td>
      <td>0.56259</td>
      <td>0.39732</td>
      <td>0.05403</td>
      <td>0.45541</td>
      <td>...</td>
      <td>0.16547</td>
      <td>0.54302</td>
      <td>0.61628</td>
      <td>0.16547</td>
      <td>0.55892</td>
      <td>0.71637</td>
      <td>0.40960</td>
      <td>0.46636</td>
      <td>0.75333</td>
      <td>0.11692</td>
    </tr>
    <tr>
      <th>319</th>
      <td>0.55132</td>
      <td>0.30205</td>
      <td>-0.01594</td>
      <td>0.46481</td>
      <td>0.29754</td>
      <td>-0.15477</td>
      <td>0.56169</td>
      <td>0.39692</td>
      <td>0.05044</td>
      <td>0.45408</td>
      <td>...</td>
      <td>0.16026</td>
      <td>0.54296</td>
      <td>0.61533</td>
      <td>0.16026</td>
      <td>0.55892</td>
      <td>0.71635</td>
      <td>0.40911</td>
      <td>0.46649</td>
      <td>0.75295</td>
      <td>0.13989</td>
    </tr>
    <tr>
      <th>320</th>
      <td>0.55129</td>
      <td>0.30215</td>
      <td>-0.01802</td>
      <td>0.46458</td>
      <td>0.29788</td>
      <td>-0.15370</td>
      <td>0.55972</td>
      <td>0.39691</td>
      <td>0.04819</td>
      <td>0.45352</td>
      <td>...</td>
      <td>0.15908</td>
      <td>0.54262</td>
      <td>0.61436</td>
      <td>0.15908</td>
      <td>0.55891</td>
      <td>0.71635</td>
      <td>0.40419</td>
      <td>0.46650</td>
      <td>0.75271</td>
      <td>0.14544</td>
    </tr>
    <tr>
      <th>321</th>
      <td>0.55133</td>
      <td>0.30224</td>
      <td>-0.01675</td>
      <td>0.46447</td>
      <td>0.29789</td>
      <td>-0.15114</td>
      <td>0.55764</td>
      <td>0.39705</td>
      <td>0.04952</td>
      <td>0.45347</td>
      <td>...</td>
      <td>0.15528</td>
      <td>0.54253</td>
      <td>0.61370</td>
      <td>0.15528</td>
      <td>0.55904</td>
      <td>0.71641</td>
      <td>0.40339</td>
      <td>0.46652</td>
      <td>0.75227</td>
      <td>0.15932</td>
    </tr>
    <tr>
      <th>322</th>
      <td>0.55135</td>
      <td>0.30299</td>
      <td>-0.01995</td>
      <td>0.46441</td>
      <td>0.29832</td>
      <td>-0.15196</td>
      <td>0.55731</td>
      <td>0.39780</td>
      <td>0.04663</td>
      <td>0.45342</td>
      <td>...</td>
      <td>0.15612</td>
      <td>0.54251</td>
      <td>0.61321</td>
      <td>0.15612</td>
      <td>0.55904</td>
      <td>0.71642</td>
      <td>0.40245</td>
      <td>0.46653</td>
      <td>0.75217</td>
      <td>0.15390</td>
    </tr>
  </tbody>
</table>
<p>323 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand135_3 = pd.read_csv('datacsv\\sqaut_bad_hand135_3.csv')
sqaut_bad_hand135_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54630</td>
      <td>0.32416</td>
      <td>0.05275</td>
      <td>0.48900</td>
      <td>0.30947</td>
      <td>-0.24549</td>
      <td>0.59781</td>
      <td>0.37970</td>
      <td>0.07353</td>
      <td>0.54639</td>
      <td>...</td>
      <td>0.15913</td>
      <td>0.53480</td>
      <td>0.61911</td>
      <td>0.15913</td>
      <td>0.54382</td>
      <td>0.70911</td>
      <td>0.45702</td>
      <td>0.47716</td>
      <td>0.75442</td>
      <td>0.02534</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54887</td>
      <td>0.32481</td>
      <td>0.03688</td>
      <td>0.48938</td>
      <td>0.30983</td>
      <td>-0.23618</td>
      <td>0.59991</td>
      <td>0.37923</td>
      <td>0.02513</td>
      <td>0.54441</td>
      <td>...</td>
      <td>0.17516</td>
      <td>0.53502</td>
      <td>0.61676</td>
      <td>0.17516</td>
      <td>0.54101</td>
      <td>0.70875</td>
      <td>0.44358</td>
      <td>0.47724</td>
      <td>0.75475</td>
      <td>-0.06828</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.55021</td>
      <td>0.32892</td>
      <td>0.01671</td>
      <td>0.49040</td>
      <td>0.31623</td>
      <td>-0.24289</td>
      <td>0.60397</td>
      <td>0.37916</td>
      <td>0.00623</td>
      <td>0.54568</td>
      <td>...</td>
      <td>0.20987</td>
      <td>0.53564</td>
      <td>0.61336</td>
      <td>0.20987</td>
      <td>0.54070</td>
      <td>0.70844</td>
      <td>0.47016</td>
      <td>0.47743</td>
      <td>0.75508</td>
      <td>-0.14449</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.55108</td>
      <td>0.33157</td>
      <td>0.02199</td>
      <td>0.49093</td>
      <td>0.31838</td>
      <td>-0.24229</td>
      <td>0.60492</td>
      <td>0.37917</td>
      <td>0.01622</td>
      <td>0.54649</td>
      <td>...</td>
      <td>0.22557</td>
      <td>0.53585</td>
      <td>0.61339</td>
      <td>0.22557</td>
      <td>0.54081</td>
      <td>0.70783</td>
      <td>0.50386</td>
      <td>0.47743</td>
      <td>0.75578</td>
      <td>-0.18171</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.55196</td>
      <td>0.33665</td>
      <td>0.01735</td>
      <td>0.49231</td>
      <td>0.32504</td>
      <td>-0.22756</td>
      <td>0.60665</td>
      <td>0.38068</td>
      <td>-0.03270</td>
      <td>0.54965</td>
      <td>...</td>
      <td>0.20333</td>
      <td>0.53586</td>
      <td>0.61372</td>
      <td>0.20333</td>
      <td>0.54084</td>
      <td>0.70630</td>
      <td>0.50126</td>
      <td>0.47746</td>
      <td>0.75598</td>
      <td>-0.21453</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>280</th>
      <td>0.54114</td>
      <td>0.31154</td>
      <td>0.04394</td>
      <td>0.46930</td>
      <td>0.30227</td>
      <td>-0.22749</td>
      <td>0.55213</td>
      <td>0.40656</td>
      <td>0.11487</td>
      <td>0.47361</td>
      <td>...</td>
      <td>0.24254</td>
      <td>0.54437</td>
      <td>0.61196</td>
      <td>0.24254</td>
      <td>0.54459</td>
      <td>0.71118</td>
      <td>0.44869</td>
      <td>0.47905</td>
      <td>0.76069</td>
      <td>-0.00817</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.54092</td>
      <td>0.31170</td>
      <td>0.04629</td>
      <td>0.46932</td>
      <td>0.30241</td>
      <td>-0.22742</td>
      <td>0.55192</td>
      <td>0.40676</td>
      <td>0.11752</td>
      <td>0.47365</td>
      <td>...</td>
      <td>0.23983</td>
      <td>0.54444</td>
      <td>0.61182</td>
      <td>0.23983</td>
      <td>0.54477</td>
      <td>0.71120</td>
      <td>0.44555</td>
      <td>0.47903</td>
      <td>0.76067</td>
      <td>-0.00740</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.54087</td>
      <td>0.31173</td>
      <td>0.04608</td>
      <td>0.46937</td>
      <td>0.30249</td>
      <td>-0.22721</td>
      <td>0.55191</td>
      <td>0.40693</td>
      <td>0.11734</td>
      <td>0.47376</td>
      <td>...</td>
      <td>0.23928</td>
      <td>0.54450</td>
      <td>0.61184</td>
      <td>0.23928</td>
      <td>0.54487</td>
      <td>0.71123</td>
      <td>0.44593</td>
      <td>0.47902</td>
      <td>0.76067</td>
      <td>-0.00689</td>
    </tr>
    <tr>
      <th>283</th>
      <td>0.54080</td>
      <td>0.31177</td>
      <td>0.04609</td>
      <td>0.46941</td>
      <td>0.30256</td>
      <td>-0.22716</td>
      <td>0.55190</td>
      <td>0.40709</td>
      <td>0.11774</td>
      <td>0.47384</td>
      <td>...</td>
      <td>0.23708</td>
      <td>0.54459</td>
      <td>0.61190</td>
      <td>0.23708</td>
      <td>0.54491</td>
      <td>0.71133</td>
      <td>0.44272</td>
      <td>0.47902</td>
      <td>0.76061</td>
      <td>-0.00515</td>
    </tr>
    <tr>
      <th>284</th>
      <td>0.54073</td>
      <td>0.31178</td>
      <td>0.04597</td>
      <td>0.46947</td>
      <td>0.30257</td>
      <td>-0.22768</td>
      <td>0.55195</td>
      <td>0.40724</td>
      <td>0.11762</td>
      <td>0.47387</td>
      <td>...</td>
      <td>0.23723</td>
      <td>0.54464</td>
      <td>0.61195</td>
      <td>0.23723</td>
      <td>0.54494</td>
      <td>0.71146</td>
      <td>0.44345</td>
      <td>0.47903</td>
      <td>0.76053</td>
      <td>-0.00204</td>
    </tr>
  </tbody>
</table>
<p>285 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand155_3 = pd.read_csv('datacsv\\sqaut_bad_hand155_3.csv')
sqaut_bad_hand155_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.53449</td>
      <td>0.30906</td>
      <td>0.07394</td>
      <td>0.52100</td>
      <td>0.31289</td>
      <td>-0.28064</td>
      <td>0.56583</td>
      <td>0.38632</td>
      <td>0.14950</td>
      <td>0.57105</td>
      <td>...</td>
      <td>0.24278</td>
      <td>0.53001</td>
      <td>0.61491</td>
      <td>0.24278</td>
      <td>0.51734</td>
      <td>0.72253</td>
      <td>0.42842</td>
      <td>0.49910</td>
      <td>0.77053</td>
      <td>0.12284</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.53405</td>
      <td>0.30945</td>
      <td>0.07232</td>
      <td>0.52104</td>
      <td>0.31492</td>
      <td>-0.28342</td>
      <td>0.55887</td>
      <td>0.39003</td>
      <td>0.15083</td>
      <td>0.57388</td>
      <td>...</td>
      <td>0.27094</td>
      <td>0.52342</td>
      <td>0.61651</td>
      <td>0.27094</td>
      <td>0.51708</td>
      <td>0.72263</td>
      <td>0.46402</td>
      <td>0.49863</td>
      <td>0.76881</td>
      <td>0.19318</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.53425</td>
      <td>0.31343</td>
      <td>0.07534</td>
      <td>0.52253</td>
      <td>0.32267</td>
      <td>-0.27766</td>
      <td>0.55916</td>
      <td>0.38912</td>
      <td>0.15148</td>
      <td>0.57958</td>
      <td>...</td>
      <td>0.27140</td>
      <td>0.52415</td>
      <td>0.61989</td>
      <td>0.27140</td>
      <td>0.51712</td>
      <td>0.72286</td>
      <td>0.45982</td>
      <td>0.49837</td>
      <td>0.76861</td>
      <td>0.18151</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.53433</td>
      <td>0.31455</td>
      <td>0.07196</td>
      <td>0.52336</td>
      <td>0.32584</td>
      <td>-0.27912</td>
      <td>0.55941</td>
      <td>0.38964</td>
      <td>0.15189</td>
      <td>0.58123</td>
      <td>...</td>
      <td>0.28218</td>
      <td>0.52462</td>
      <td>0.61997</td>
      <td>0.28218</td>
      <td>0.51826</td>
      <td>0.72170</td>
      <td>0.47821</td>
      <td>0.49780</td>
      <td>0.76760</td>
      <td>0.18784</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.53709</td>
      <td>0.31882</td>
      <td>0.06838</td>
      <td>0.52441</td>
      <td>0.33084</td>
      <td>-0.28157</td>
      <td>0.55976</td>
      <td>0.39441</td>
      <td>0.16014</td>
      <td>0.58277</td>
      <td>...</td>
      <td>0.27835</td>
      <td>0.52423</td>
      <td>0.61844</td>
      <td>0.27835</td>
      <td>0.51885</td>
      <td>0.71860</td>
      <td>0.47500</td>
      <td>0.49748</td>
      <td>0.76647</td>
      <td>0.16958</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>337</th>
      <td>0.53786</td>
      <td>0.29921</td>
      <td>0.05967</td>
      <td>0.49682</td>
      <td>0.29069</td>
      <td>-0.28505</td>
      <td>0.51811</td>
      <td>0.38060</td>
      <td>0.11718</td>
      <td>0.46043</td>
      <td>...</td>
      <td>0.27986</td>
      <td>0.52813</td>
      <td>0.60869</td>
      <td>0.27986</td>
      <td>0.51940</td>
      <td>0.71088</td>
      <td>0.47204</td>
      <td>0.49369</td>
      <td>0.75638</td>
      <td>0.09951</td>
    </tr>
    <tr>
      <th>338</th>
      <td>0.53664</td>
      <td>0.29932</td>
      <td>0.06358</td>
      <td>0.49693</td>
      <td>0.29328</td>
      <td>-0.28194</td>
      <td>0.51622</td>
      <td>0.38025</td>
      <td>0.11817</td>
      <td>0.46188</td>
      <td>...</td>
      <td>0.28275</td>
      <td>0.52816</td>
      <td>0.61068</td>
      <td>0.28275</td>
      <td>0.51920</td>
      <td>0.71090</td>
      <td>0.47254</td>
      <td>0.49343</td>
      <td>0.75667</td>
      <td>0.16311</td>
    </tr>
    <tr>
      <th>339</th>
      <td>0.53326</td>
      <td>0.29297</td>
      <td>0.06908</td>
      <td>0.49809</td>
      <td>0.29170</td>
      <td>-0.27965</td>
      <td>0.50999</td>
      <td>0.37182</td>
      <td>0.12299</td>
      <td>0.45948</td>
      <td>...</td>
      <td>0.28922</td>
      <td>0.52823</td>
      <td>0.61169</td>
      <td>0.28922</td>
      <td>0.51925</td>
      <td>0.71152</td>
      <td>0.47688</td>
      <td>0.49317</td>
      <td>0.75673</td>
      <td>0.11473</td>
    </tr>
    <tr>
      <th>340</th>
      <td>0.52842</td>
      <td>0.28712</td>
      <td>0.07733</td>
      <td>0.49874</td>
      <td>0.29153</td>
      <td>-0.28502</td>
      <td>0.50493</td>
      <td>0.36669</td>
      <td>0.13848</td>
      <td>0.46194</td>
      <td>...</td>
      <td>0.31035</td>
      <td>0.52853</td>
      <td>0.61219</td>
      <td>0.31035</td>
      <td>0.51934</td>
      <td>0.71138</td>
      <td>0.50980</td>
      <td>0.49315</td>
      <td>0.75682</td>
      <td>0.10220</td>
    </tr>
    <tr>
      <th>341</th>
      <td>0.52826</td>
      <td>0.28625</td>
      <td>0.07662</td>
      <td>0.49889</td>
      <td>0.29294</td>
      <td>-0.28930</td>
      <td>0.50546</td>
      <td>0.36697</td>
      <td>0.15150</td>
      <td>0.46055</td>
      <td>...</td>
      <td>0.33538</td>
      <td>0.52918</td>
      <td>0.61347</td>
      <td>0.33538</td>
      <td>0.51939</td>
      <td>0.71148</td>
      <td>0.55301</td>
      <td>0.49302</td>
      <td>0.75793</td>
      <td>0.10905</td>
    </tr>
  </tbody>
</table>
<p>342 rows × 36 columns</p>
</div>




```python
sqaut_bad_hand180_3 = pd.read_csv('datacsv\\sqaut_bad_hand180_3.csv')
sqaut_bad_hand180_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.51431</td>
      <td>0.41589</td>
      <td>0.04237</td>
      <td>0.51341</td>
      <td>0.42274</td>
      <td>-0.28334</td>
      <td>0.56897</td>
      <td>0.45134</td>
      <td>0.10828</td>
      <td>0.56936</td>
      <td>...</td>
      <td>0.21610</td>
      <td>0.46411</td>
      <td>0.65919</td>
      <td>0.21610</td>
      <td>0.46393</td>
      <td>0.75879</td>
      <td>0.35650</td>
      <td>0.46099</td>
      <td>0.78618</td>
      <td>0.13398</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.51483</td>
      <td>0.41795</td>
      <td>0.03702</td>
      <td>0.51373</td>
      <td>0.42475</td>
      <td>-0.29001</td>
      <td>0.56997</td>
      <td>0.45205</td>
      <td>0.09527</td>
      <td>0.57292</td>
      <td>...</td>
      <td>0.24179</td>
      <td>0.46440</td>
      <td>0.65486</td>
      <td>0.24179</td>
      <td>0.46433</td>
      <td>0.74852</td>
      <td>0.41098</td>
      <td>0.46103</td>
      <td>0.78494</td>
      <td>0.08619</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.51483</td>
      <td>0.42438</td>
      <td>0.02552</td>
      <td>0.51583</td>
      <td>0.43293</td>
      <td>-0.30191</td>
      <td>0.57456</td>
      <td>0.45741</td>
      <td>0.08037</td>
      <td>0.57685</td>
      <td>...</td>
      <td>0.26730</td>
      <td>0.46474</td>
      <td>0.65024</td>
      <td>0.26730</td>
      <td>0.46446</td>
      <td>0.73989</td>
      <td>0.45944</td>
      <td>0.46100</td>
      <td>0.78248</td>
      <td>0.10527</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.51545</td>
      <td>0.42738</td>
      <td>0.03768</td>
      <td>0.51630</td>
      <td>0.43512</td>
      <td>-0.29588</td>
      <td>0.57571</td>
      <td>0.45900</td>
      <td>0.08106</td>
      <td>0.57678</td>
      <td>...</td>
      <td>0.25787</td>
      <td>0.46470</td>
      <td>0.64849</td>
      <td>0.25787</td>
      <td>0.46441</td>
      <td>0.73994</td>
      <td>0.43169</td>
      <td>0.46100</td>
      <td>0.78190</td>
      <td>0.00014</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.51616</td>
      <td>0.43388</td>
      <td>0.03677</td>
      <td>0.51770</td>
      <td>0.44231</td>
      <td>-0.29515</td>
      <td>0.57802</td>
      <td>0.46343</td>
      <td>0.08381</td>
      <td>0.58083</td>
      <td>...</td>
      <td>0.19626</td>
      <td>0.46494</td>
      <td>0.64933</td>
      <td>0.19626</td>
      <td>0.46387</td>
      <td>0.74237</td>
      <td>0.32645</td>
      <td>0.46101</td>
      <td>0.78192</td>
      <td>-0.06958</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>258</th>
      <td>0.47257</td>
      <td>0.36845</td>
      <td>0.11056</td>
      <td>0.47186</td>
      <td>0.36841</td>
      <td>-0.21236</td>
      <td>0.46611</td>
      <td>0.45939</td>
      <td>0.11661</td>
      <td>0.47333</td>
      <td>...</td>
      <td>0.16197</td>
      <td>0.47277</td>
      <td>0.65535</td>
      <td>0.16197</td>
      <td>0.45755</td>
      <td>0.76546</td>
      <td>0.25824</td>
      <td>0.45859</td>
      <td>0.78337</td>
      <td>0.06042</td>
    </tr>
    <tr>
      <th>259</th>
      <td>0.47270</td>
      <td>0.36848</td>
      <td>0.11002</td>
      <td>0.47172</td>
      <td>0.36843</td>
      <td>-0.21133</td>
      <td>0.46649</td>
      <td>0.45908</td>
      <td>0.11608</td>
      <td>0.47226</td>
      <td>...</td>
      <td>0.16225</td>
      <td>0.47279</td>
      <td>0.65531</td>
      <td>0.16225</td>
      <td>0.45768</td>
      <td>0.76540</td>
      <td>0.25855</td>
      <td>0.45866</td>
      <td>0.78305</td>
      <td>0.06200</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.47280</td>
      <td>0.36745</td>
      <td>0.11078</td>
      <td>0.47128</td>
      <td>0.36734</td>
      <td>-0.21168</td>
      <td>0.46636</td>
      <td>0.45842</td>
      <td>0.11651</td>
      <td>0.47176</td>
      <td>...</td>
      <td>0.16178</td>
      <td>0.47281</td>
      <td>0.65395</td>
      <td>0.16178</td>
      <td>0.45769</td>
      <td>0.76511</td>
      <td>0.25744</td>
      <td>0.45867</td>
      <td>0.78224</td>
      <td>0.06203</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.47271</td>
      <td>0.36753</td>
      <td>0.11033</td>
      <td>0.47127</td>
      <td>0.36741</td>
      <td>-0.20937</td>
      <td>0.46641</td>
      <td>0.45838</td>
      <td>0.11540</td>
      <td>0.47144</td>
      <td>...</td>
      <td>0.16117</td>
      <td>0.47300</td>
      <td>0.65447</td>
      <td>0.16117</td>
      <td>0.45771</td>
      <td>0.76516</td>
      <td>0.25645</td>
      <td>0.45873</td>
      <td>0.78227</td>
      <td>0.06220</td>
    </tr>
    <tr>
      <th>262</th>
      <td>0.47256</td>
      <td>0.36759</td>
      <td>0.11009</td>
      <td>0.47116</td>
      <td>0.36750</td>
      <td>-0.20995</td>
      <td>0.46594</td>
      <td>0.45841</td>
      <td>0.11508</td>
      <td>0.47064</td>
      <td>...</td>
      <td>0.16177</td>
      <td>0.47300</td>
      <td>0.65507</td>
      <td>0.16177</td>
      <td>0.45765</td>
      <td>0.76513</td>
      <td>0.25820</td>
      <td>0.45888</td>
      <td>0.78233</td>
      <td>0.06472</td>
    </tr>
  </tbody>
</table>
<p>263 rows × 36 columns</p>
</div>




```python
sqaut_bad_0_3 = pd.read_csv('datacsv\\sqaut_bad_0_3.csv')
sqaut_bad_0_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50230</td>
      <td>0.34957</td>
      <td>-0.19627</td>
      <td>0.49521</td>
      <td>0.35095</td>
      <td>0.11890</td>
      <td>0.48627</td>
      <td>0.39717</td>
      <td>-0.26546</td>
      <td>0.48566</td>
      <td>...</td>
      <td>-0.08202</td>
      <td>0.54431</td>
      <td>0.64402</td>
      <td>-0.08202</td>
      <td>0.52834</td>
      <td>0.75622</td>
      <td>0.02070</td>
      <td>0.52636</td>
      <td>0.72521</td>
      <td>0.26569</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50061</td>
      <td>0.35285</td>
      <td>-0.20056</td>
      <td>0.49621</td>
      <td>0.35415</td>
      <td>0.11981</td>
      <td>0.48423</td>
      <td>0.40927</td>
      <td>-0.22379</td>
      <td>0.49204</td>
      <td>...</td>
      <td>-0.08373</td>
      <td>0.54190</td>
      <td>0.64321</td>
      <td>-0.08373</td>
      <td>0.52798</td>
      <td>0.75534</td>
      <td>0.03636</td>
      <td>0.52712</td>
      <td>0.72702</td>
      <td>0.25094</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50069</td>
      <td>0.36915</td>
      <td>-0.24204</td>
      <td>0.49581</td>
      <td>0.36336</td>
      <td>0.07000</td>
      <td>0.48904</td>
      <td>0.42073</td>
      <td>-0.33295</td>
      <td>0.49470</td>
      <td>...</td>
      <td>-0.08322</td>
      <td>0.53895</td>
      <td>0.64332</td>
      <td>-0.08322</td>
      <td>0.52763</td>
      <td>0.75372</td>
      <td>0.05382</td>
      <td>0.52741</td>
      <td>0.72758</td>
      <td>0.22471</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50048</td>
      <td>0.37052</td>
      <td>-0.22713</td>
      <td>0.49574</td>
      <td>0.36720</td>
      <td>0.08654</td>
      <td>0.49082</td>
      <td>0.41602</td>
      <td>-0.33263</td>
      <td>0.49544</td>
      <td>...</td>
      <td>-0.09082</td>
      <td>0.53705</td>
      <td>0.64378</td>
      <td>-0.09082</td>
      <td>0.52766</td>
      <td>0.75347</td>
      <td>0.04927</td>
      <td>0.52887</td>
      <td>0.72870</td>
      <td>0.20815</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.49890</td>
      <td>0.38406</td>
      <td>-0.23024</td>
      <td>0.49554</td>
      <td>0.37153</td>
      <td>0.08858</td>
      <td>0.49055</td>
      <td>0.45127</td>
      <td>-0.25706</td>
      <td>0.49553</td>
      <td>...</td>
      <td>-0.09115</td>
      <td>0.53492</td>
      <td>0.64386</td>
      <td>-0.09115</td>
      <td>0.52769</td>
      <td>0.75350</td>
      <td>0.04579</td>
      <td>0.54060</td>
      <td>0.72931</td>
      <td>0.26124</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.53125</td>
      <td>0.29828</td>
      <td>-0.22022</td>
      <td>0.53683</td>
      <td>0.30307</td>
      <td>0.11420</td>
      <td>0.50002</td>
      <td>0.38060</td>
      <td>-0.19590</td>
      <td>0.52449</td>
      <td>...</td>
      <td>-0.02391</td>
      <td>0.52356</td>
      <td>0.62850</td>
      <td>-0.02391</td>
      <td>0.52784</td>
      <td>0.75199</td>
      <td>0.04719</td>
      <td>0.52511</td>
      <td>0.72324</td>
      <td>0.32901</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.53110</td>
      <td>0.29832</td>
      <td>-0.21962</td>
      <td>0.53662</td>
      <td>0.30321</td>
      <td>0.11319</td>
      <td>0.49967</td>
      <td>0.38066</td>
      <td>-0.19645</td>
      <td>0.52370</td>
      <td>...</td>
      <td>-0.02706</td>
      <td>0.52356</td>
      <td>0.62808</td>
      <td>-0.02706</td>
      <td>0.52781</td>
      <td>0.75168</td>
      <td>0.04029</td>
      <td>0.52467</td>
      <td>0.72312</td>
      <td>0.32711</td>
    </tr>
    <tr>
      <th>262</th>
      <td>0.53075</td>
      <td>0.29820</td>
      <td>-0.21932</td>
      <td>0.53652</td>
      <td>0.30298</td>
      <td>0.11308</td>
      <td>0.49980</td>
      <td>0.38089</td>
      <td>-0.19899</td>
      <td>0.52355</td>
      <td>...</td>
      <td>-0.02634</td>
      <td>0.52359</td>
      <td>0.62799</td>
      <td>-0.02634</td>
      <td>0.52771</td>
      <td>0.75154</td>
      <td>0.04358</td>
      <td>0.52455</td>
      <td>0.72317</td>
      <td>0.31113</td>
    </tr>
    <tr>
      <th>263</th>
      <td>0.53051</td>
      <td>0.29814</td>
      <td>-0.21933</td>
      <td>0.53641</td>
      <td>0.30294</td>
      <td>0.11269</td>
      <td>0.49999</td>
      <td>0.38085</td>
      <td>-0.20885</td>
      <td>0.52358</td>
      <td>...</td>
      <td>-0.02618</td>
      <td>0.52361</td>
      <td>0.62797</td>
      <td>-0.02618</td>
      <td>0.52763</td>
      <td>0.75145</td>
      <td>0.04444</td>
      <td>0.52448</td>
      <td>0.72323</td>
      <td>0.30759</td>
    </tr>
    <tr>
      <th>264</th>
      <td>0.53020</td>
      <td>0.29917</td>
      <td>-0.22060</td>
      <td>0.53640</td>
      <td>0.30379</td>
      <td>0.11197</td>
      <td>0.50006</td>
      <td>0.38465</td>
      <td>-0.20744</td>
      <td>0.52360</td>
      <td>...</td>
      <td>-0.02488</td>
      <td>0.52327</td>
      <td>0.62795</td>
      <td>-0.02488</td>
      <td>0.52713</td>
      <td>0.75184</td>
      <td>0.04603</td>
      <td>0.52423</td>
      <td>0.72322</td>
      <td>0.32626</td>
    </tr>
  </tbody>
</table>
<p>265 rows × 36 columns</p>
</div>




```python
sqaut_bad_25_3 = pd.read_csv('datacsv\\sqaut_bad_25_3.csv')
sqaut_bad_25_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.55025</td>
      <td>0.31274</td>
      <td>-0.16175</td>
      <td>0.49931</td>
      <td>0.32566</td>
      <td>0.06976</td>
      <td>0.51412</td>
      <td>0.39818</td>
      <td>-0.11583</td>
      <td>0.47491</td>
      <td>...</td>
      <td>-0.11764</td>
      <td>0.55215</td>
      <td>0.62463</td>
      <td>-0.11764</td>
      <td>0.56438</td>
      <td>0.74569</td>
      <td>-0.09804</td>
      <td>0.50326</td>
      <td>0.69294</td>
      <td>0.49647</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.55126</td>
      <td>0.31526</td>
      <td>-0.16252</td>
      <td>0.49820</td>
      <td>0.32859</td>
      <td>0.07198</td>
      <td>0.51978</td>
      <td>0.39862</td>
      <td>-0.14228</td>
      <td>0.47454</td>
      <td>...</td>
      <td>-0.10477</td>
      <td>0.55594</td>
      <td>0.62457</td>
      <td>-0.10477</td>
      <td>0.56609</td>
      <td>0.74570</td>
      <td>-0.07277</td>
      <td>0.50593</td>
      <td>0.69301</td>
      <td>0.47569</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.55126</td>
      <td>0.32371</td>
      <td>-0.15897</td>
      <td>0.49614</td>
      <td>0.33604</td>
      <td>0.07465</td>
      <td>0.51861</td>
      <td>0.39892</td>
      <td>-0.14077</td>
      <td>0.47301</td>
      <td>...</td>
      <td>-0.13110</td>
      <td>0.55746</td>
      <td>0.62409</td>
      <td>-0.13110</td>
      <td>0.56704</td>
      <td>0.74573</td>
      <td>-0.11450</td>
      <td>0.50748</td>
      <td>0.69283</td>
      <td>0.51421</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.55128</td>
      <td>0.32610</td>
      <td>-0.16250</td>
      <td>0.49567</td>
      <td>0.33758</td>
      <td>0.07446</td>
      <td>0.51841</td>
      <td>0.40152</td>
      <td>-0.14359</td>
      <td>0.47210</td>
      <td>...</td>
      <td>-0.11894</td>
      <td>0.55817</td>
      <td>0.62385</td>
      <td>-0.11894</td>
      <td>0.56741</td>
      <td>0.74564</td>
      <td>-0.09863</td>
      <td>0.50755</td>
      <td>0.69277</td>
      <td>0.51797</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.55024</td>
      <td>0.33103</td>
      <td>-0.16091</td>
      <td>0.49392</td>
      <td>0.34446</td>
      <td>0.07374</td>
      <td>0.51653</td>
      <td>0.40318</td>
      <td>-0.14164</td>
      <td>0.46978</td>
      <td>...</td>
      <td>-0.11882</td>
      <td>0.56036</td>
      <td>0.62386</td>
      <td>-0.11882</td>
      <td>0.56769</td>
      <td>0.74535</td>
      <td>-0.09588</td>
      <td>0.50751</td>
      <td>0.69275</td>
      <td>0.51318</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>258</th>
      <td>0.57363</td>
      <td>0.31260</td>
      <td>-0.14056</td>
      <td>0.51146</td>
      <td>0.31600</td>
      <td>0.06948</td>
      <td>0.55836</td>
      <td>0.40531</td>
      <td>-0.12288</td>
      <td>0.49067</td>
      <td>...</td>
      <td>-0.07415</td>
      <td>0.54729</td>
      <td>0.61330</td>
      <td>-0.07415</td>
      <td>0.56606</td>
      <td>0.73997</td>
      <td>-0.01089</td>
      <td>0.50506</td>
      <td>0.69503</td>
      <td>0.35864</td>
    </tr>
    <tr>
      <th>259</th>
      <td>0.57346</td>
      <td>0.31214</td>
      <td>-0.14180</td>
      <td>0.51146</td>
      <td>0.31575</td>
      <td>0.06941</td>
      <td>0.55625</td>
      <td>0.40055</td>
      <td>-0.11936</td>
      <td>0.49068</td>
      <td>...</td>
      <td>-0.07371</td>
      <td>0.54702</td>
      <td>0.61280</td>
      <td>-0.07371</td>
      <td>0.56597</td>
      <td>0.73980</td>
      <td>-0.00996</td>
      <td>0.50463</td>
      <td>0.69475</td>
      <td>0.35762</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.57337</td>
      <td>0.31194</td>
      <td>-0.14192</td>
      <td>0.51146</td>
      <td>0.31549</td>
      <td>0.07148</td>
      <td>0.55630</td>
      <td>0.39922</td>
      <td>-0.11838</td>
      <td>0.49084</td>
      <td>...</td>
      <td>-0.07602</td>
      <td>0.54660</td>
      <td>0.61232</td>
      <td>-0.07602</td>
      <td>0.56585</td>
      <td>0.73972</td>
      <td>-0.01576</td>
      <td>0.50434</td>
      <td>0.69452</td>
      <td>0.35609</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.57359</td>
      <td>0.31281</td>
      <td>-0.14923</td>
      <td>0.51247</td>
      <td>0.31570</td>
      <td>0.07139</td>
      <td>0.55342</td>
      <td>0.40131</td>
      <td>-0.11932</td>
      <td>0.49141</td>
      <td>...</td>
      <td>-0.07620</td>
      <td>0.54700</td>
      <td>0.61546</td>
      <td>-0.07620</td>
      <td>0.56603</td>
      <td>0.74209</td>
      <td>-0.01699</td>
      <td>0.50459</td>
      <td>0.69592</td>
      <td>0.36960</td>
    </tr>
    <tr>
      <th>262</th>
      <td>0.57389</td>
      <td>0.31345</td>
      <td>-0.15182</td>
      <td>0.51312</td>
      <td>0.31576</td>
      <td>0.07119</td>
      <td>0.55247</td>
      <td>0.40337</td>
      <td>-0.12232</td>
      <td>0.49168</td>
      <td>...</td>
      <td>-0.07642</td>
      <td>0.54721</td>
      <td>0.61691</td>
      <td>-0.07642</td>
      <td>0.56603</td>
      <td>0.74280</td>
      <td>-0.01791</td>
      <td>0.50458</td>
      <td>0.69659</td>
      <td>0.38048</td>
    </tr>
  </tbody>
</table>
<p>263 rows × 36 columns</p>
</div>




```python
sqaut_bad_45_3 = pd.read_csv('datacsv\\sqaut_bad_45_3.csv')
sqaut_bad_45_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.54228</td>
      <td>0.40140</td>
      <td>-0.25255</td>
      <td>0.47538</td>
      <td>0.42059</td>
      <td>-0.09226</td>
      <td>0.53718</td>
      <td>0.46832</td>
      <td>-0.22234</td>
      <td>0.46518</td>
      <td>...</td>
      <td>-0.17496</td>
      <td>0.56280</td>
      <td>0.64103</td>
      <td>-0.17496</td>
      <td>0.56894</td>
      <td>0.74322</td>
      <td>-0.07072</td>
      <td>0.48611</td>
      <td>0.69894</td>
      <td>0.22968</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.54223</td>
      <td>0.41147</td>
      <td>-0.28774</td>
      <td>0.47543</td>
      <td>0.42688</td>
      <td>-0.14520</td>
      <td>0.53827</td>
      <td>0.48614</td>
      <td>-0.37886</td>
      <td>0.46519</td>
      <td>...</td>
      <td>-0.20848</td>
      <td>0.56403</td>
      <td>0.63969</td>
      <td>-0.20848</td>
      <td>0.56920</td>
      <td>0.74153</td>
      <td>-0.05839</td>
      <td>0.48598</td>
      <td>0.69884</td>
      <td>0.15014</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.54223</td>
      <td>0.42569</td>
      <td>-0.30970</td>
      <td>0.47547</td>
      <td>0.43705</td>
      <td>-0.15448</td>
      <td>0.53818</td>
      <td>0.50031</td>
      <td>-0.35847</td>
      <td>0.46583</td>
      <td>...</td>
      <td>-0.21183</td>
      <td>0.56488</td>
      <td>0.63975</td>
      <td>-0.21183</td>
      <td>0.56924</td>
      <td>0.74193</td>
      <td>-0.04977</td>
      <td>0.48574</td>
      <td>0.69879</td>
      <td>0.09880</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.54219</td>
      <td>0.42871</td>
      <td>-0.31089</td>
      <td>0.47555</td>
      <td>0.43920</td>
      <td>-0.15736</td>
      <td>0.53844</td>
      <td>0.50118</td>
      <td>-0.36381</td>
      <td>0.46583</td>
      <td>...</td>
      <td>-0.20994</td>
      <td>0.56542</td>
      <td>0.63977</td>
      <td>-0.20994</td>
      <td>0.57332</td>
      <td>0.74174</td>
      <td>-0.05443</td>
      <td>0.48567</td>
      <td>0.69792</td>
      <td>0.14925</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.54219</td>
      <td>0.44053</td>
      <td>-0.29537</td>
      <td>0.47555</td>
      <td>0.44994</td>
      <td>-0.15555</td>
      <td>0.53876</td>
      <td>0.51319</td>
      <td>-0.27447</td>
      <td>0.46599</td>
      <td>...</td>
      <td>-0.23710</td>
      <td>0.56561</td>
      <td>0.63814</td>
      <td>-0.23710</td>
      <td>0.57043</td>
      <td>0.74390</td>
      <td>-0.12082</td>
      <td>0.48543</td>
      <td>0.69734</td>
      <td>0.03421</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>217</th>
      <td>0.57852</td>
      <td>0.31291</td>
      <td>-0.10961</td>
      <td>0.50411</td>
      <td>0.31255</td>
      <td>0.01557</td>
      <td>0.56014</td>
      <td>0.39146</td>
      <td>-0.13404</td>
      <td>0.48592</td>
      <td>...</td>
      <td>-0.02122</td>
      <td>0.55573</td>
      <td>0.61882</td>
      <td>-0.02122</td>
      <td>0.56880</td>
      <td>0.73922</td>
      <td>0.08856</td>
      <td>0.48815</td>
      <td>0.69719</td>
      <td>0.32021</td>
    </tr>
    <tr>
      <th>218</th>
      <td>0.57857</td>
      <td>0.31299</td>
      <td>-0.10853</td>
      <td>0.50429</td>
      <td>0.31239</td>
      <td>0.01725</td>
      <td>0.56033</td>
      <td>0.39127</td>
      <td>-0.13489</td>
      <td>0.48570</td>
      <td>...</td>
      <td>-0.01759</td>
      <td>0.55580</td>
      <td>0.61867</td>
      <td>-0.01759</td>
      <td>0.56877</td>
      <td>0.73932</td>
      <td>0.09178</td>
      <td>0.48848</td>
      <td>0.69725</td>
      <td>0.31421</td>
    </tr>
    <tr>
      <th>219</th>
      <td>0.57854</td>
      <td>0.31285</td>
      <td>-0.10790</td>
      <td>0.50423</td>
      <td>0.31245</td>
      <td>0.01638</td>
      <td>0.56038</td>
      <td>0.38937</td>
      <td>-0.13599</td>
      <td>0.48548</td>
      <td>...</td>
      <td>-0.01674</td>
      <td>0.55577</td>
      <td>0.61814</td>
      <td>-0.01674</td>
      <td>0.56878</td>
      <td>0.73930</td>
      <td>0.09813</td>
      <td>0.48865</td>
      <td>0.69726</td>
      <td>0.30373</td>
    </tr>
    <tr>
      <th>220</th>
      <td>0.57847</td>
      <td>0.31195</td>
      <td>-0.10848</td>
      <td>0.50427</td>
      <td>0.31237</td>
      <td>0.02177</td>
      <td>0.56076</td>
      <td>0.38486</td>
      <td>-0.13695</td>
      <td>0.48546</td>
      <td>...</td>
      <td>-0.01886</td>
      <td>0.55540</td>
      <td>0.61793</td>
      <td>-0.01886</td>
      <td>0.56878</td>
      <td>0.73929</td>
      <td>0.08758</td>
      <td>0.48889</td>
      <td>0.69723</td>
      <td>0.31085</td>
    </tr>
    <tr>
      <th>221</th>
      <td>0.57843</td>
      <td>0.31198</td>
      <td>-0.11540</td>
      <td>0.50458</td>
      <td>0.31247</td>
      <td>0.02411</td>
      <td>0.56074</td>
      <td>0.38595</td>
      <td>-0.14220</td>
      <td>0.48543</td>
      <td>...</td>
      <td>-0.01779</td>
      <td>0.55507</td>
      <td>0.61923</td>
      <td>-0.01779</td>
      <td>0.56877</td>
      <td>0.73940</td>
      <td>0.08859</td>
      <td>0.48918</td>
      <td>0.69813</td>
      <td>0.31318</td>
    </tr>
  </tbody>
</table>
<p>222 rows × 36 columns</p>
</div>




```python
sqaut_bad_60_3 = pd.read_csv('datacsv\\sqaut_bad_60_3.csv')
sqaut_bad_60_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.57294</td>
      <td>0.30941</td>
      <td>-0.08432</td>
      <td>0.49066</td>
      <td>0.31559</td>
      <td>-0.03783</td>
      <td>0.56428</td>
      <td>0.39032</td>
      <td>-0.15006</td>
      <td>0.47744</td>
      <td>...</td>
      <td>-0.02657</td>
      <td>0.55680</td>
      <td>0.63466</td>
      <td>-0.02657</td>
      <td>0.57143</td>
      <td>0.74495</td>
      <td>0.12028</td>
      <td>0.47416</td>
      <td>0.70965</td>
      <td>0.33541</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.57305</td>
      <td>0.30969</td>
      <td>-0.11303</td>
      <td>0.49103</td>
      <td>0.31421</td>
      <td>-0.04789</td>
      <td>0.56350</td>
      <td>0.39272</td>
      <td>-0.17318</td>
      <td>0.47711</td>
      <td>...</td>
      <td>0.00024</td>
      <td>0.55712</td>
      <td>0.63280</td>
      <td>0.00024</td>
      <td>0.57192</td>
      <td>0.74277</td>
      <td>0.16850</td>
      <td>0.47443</td>
      <td>0.70946</td>
      <td>0.35547</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.57307</td>
      <td>0.30974</td>
      <td>-0.11930</td>
      <td>0.49107</td>
      <td>0.31309</td>
      <td>-0.05434</td>
      <td>0.56315</td>
      <td>0.39344</td>
      <td>-0.18114</td>
      <td>0.47710</td>
      <td>...</td>
      <td>0.00387</td>
      <td>0.55742</td>
      <td>0.63185</td>
      <td>0.00387</td>
      <td>0.57230</td>
      <td>0.74166</td>
      <td>0.17501</td>
      <td>0.47473</td>
      <td>0.70901</td>
      <td>0.36563</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.57307</td>
      <td>0.30979</td>
      <td>-0.11879</td>
      <td>0.49109</td>
      <td>0.31237</td>
      <td>-0.05466</td>
      <td>0.56285</td>
      <td>0.39400</td>
      <td>-0.17933</td>
      <td>0.47706</td>
      <td>...</td>
      <td>0.00415</td>
      <td>0.55754</td>
      <td>0.63119</td>
      <td>0.00415</td>
      <td>0.57251</td>
      <td>0.74101</td>
      <td>0.17433</td>
      <td>0.47491</td>
      <td>0.70881</td>
      <td>0.36483</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.57307</td>
      <td>0.30943</td>
      <td>-0.11861</td>
      <td>0.49125</td>
      <td>0.31148</td>
      <td>-0.05231</td>
      <td>0.56245</td>
      <td>0.39393</td>
      <td>-0.17896</td>
      <td>0.47702</td>
      <td>...</td>
      <td>0.00168</td>
      <td>0.55755</td>
      <td>0.63078</td>
      <td>0.00168</td>
      <td>0.57275</td>
      <td>0.74078</td>
      <td>0.16732</td>
      <td>0.47523</td>
      <td>0.70864</td>
      <td>0.36234</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>250</th>
      <td>0.56290</td>
      <td>0.31015</td>
      <td>-0.11023</td>
      <td>0.48174</td>
      <td>0.31551</td>
      <td>-0.05438</td>
      <td>0.55434</td>
      <td>0.39550</td>
      <td>-0.17630</td>
      <td>0.47482</td>
      <td>...</td>
      <td>-0.00840</td>
      <td>0.55899</td>
      <td>0.62377</td>
      <td>-0.00840</td>
      <td>0.57148</td>
      <td>0.73670</td>
      <td>0.16340</td>
      <td>0.47285</td>
      <td>0.70855</td>
      <td>0.38726</td>
    </tr>
    <tr>
      <th>251</th>
      <td>0.56041</td>
      <td>0.31078</td>
      <td>-0.11052</td>
      <td>0.47863</td>
      <td>0.31593</td>
      <td>-0.05146</td>
      <td>0.55149</td>
      <td>0.39687</td>
      <td>-0.17144</td>
      <td>0.47301</td>
      <td>...</td>
      <td>-0.00224</td>
      <td>0.55710</td>
      <td>0.62348</td>
      <td>-0.00224</td>
      <td>0.57066</td>
      <td>0.73653</td>
      <td>0.16770</td>
      <td>0.47285</td>
      <td>0.70738</td>
      <td>0.39566</td>
    </tr>
    <tr>
      <th>252</th>
      <td>0.55819</td>
      <td>0.31102</td>
      <td>-0.09447</td>
      <td>0.47692</td>
      <td>0.31631</td>
      <td>-0.03866</td>
      <td>0.55200</td>
      <td>0.39264</td>
      <td>-0.16304</td>
      <td>0.47203</td>
      <td>...</td>
      <td>-0.00766</td>
      <td>0.55464</td>
      <td>0.62276</td>
      <td>-0.00766</td>
      <td>0.57053</td>
      <td>0.73656</td>
      <td>0.13129</td>
      <td>0.47297</td>
      <td>0.70706</td>
      <td>0.36868</td>
    </tr>
    <tr>
      <th>253</th>
      <td>0.55679</td>
      <td>0.31074</td>
      <td>-0.09297</td>
      <td>0.47610</td>
      <td>0.31654</td>
      <td>-0.03623</td>
      <td>0.55228</td>
      <td>0.39026</td>
      <td>-0.16589</td>
      <td>0.47081</td>
      <td>...</td>
      <td>-0.01466</td>
      <td>0.55401</td>
      <td>0.62083</td>
      <td>-0.01466</td>
      <td>0.57044</td>
      <td>0.73652</td>
      <td>0.11607</td>
      <td>0.47324</td>
      <td>0.70666</td>
      <td>0.36032</td>
    </tr>
    <tr>
      <th>254</th>
      <td>0.55420</td>
      <td>0.31097</td>
      <td>-0.09364</td>
      <td>0.47332</td>
      <td>0.31662</td>
      <td>-0.03952</td>
      <td>0.54931</td>
      <td>0.39041</td>
      <td>-0.16768</td>
      <td>0.46804</td>
      <td>...</td>
      <td>-0.01402</td>
      <td>0.55304</td>
      <td>0.62098</td>
      <td>-0.01402</td>
      <td>0.57033</td>
      <td>0.73665</td>
      <td>0.12684</td>
      <td>0.47393</td>
      <td>0.70643</td>
      <td>0.37923</td>
    </tr>
  </tbody>
</table>
<p>255 rows × 36 columns</p>
</div>




```python
sqaut_bad_90_3 = pd.read_csv('datacsv\\sqaut_bad_90_3.csv')
sqaut_bad_90_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.52669</td>
      <td>0.31255</td>
      <td>-0.05539</td>
      <td>0.44091</td>
      <td>0.30976</td>
      <td>-0.05768</td>
      <td>0.51949</td>
      <td>0.40086</td>
      <td>-0.16689</td>
      <td>0.44399</td>
      <td>...</td>
      <td>0.05288</td>
      <td>0.52541</td>
      <td>0.62869</td>
      <td>0.05288</td>
      <td>0.55009</td>
      <td>0.72271</td>
      <td>0.27626</td>
      <td>0.43755</td>
      <td>0.73263</td>
      <td>0.20128</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.52675</td>
      <td>0.31287</td>
      <td>-0.05532</td>
      <td>0.44093</td>
      <td>0.30953</td>
      <td>-0.05891</td>
      <td>0.51949</td>
      <td>0.40010</td>
      <td>-0.16696</td>
      <td>0.44344</td>
      <td>...</td>
      <td>0.06159</td>
      <td>0.52569</td>
      <td>0.62471</td>
      <td>0.06159</td>
      <td>0.54793</td>
      <td>0.72231</td>
      <td>0.28864</td>
      <td>0.43729</td>
      <td>0.73253</td>
      <td>0.21358</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.52675</td>
      <td>0.31282</td>
      <td>-0.06420</td>
      <td>0.44093</td>
      <td>0.30920</td>
      <td>-0.06660</td>
      <td>0.51945</td>
      <td>0.40104</td>
      <td>-0.16961</td>
      <td>0.44309</td>
      <td>...</td>
      <td>0.06707</td>
      <td>0.52603</td>
      <td>0.62285</td>
      <td>0.06707</td>
      <td>0.54699</td>
      <td>0.72198</td>
      <td>0.30166</td>
      <td>0.43712</td>
      <td>0.73252</td>
      <td>0.22049</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.52676</td>
      <td>0.31278</td>
      <td>-0.06734</td>
      <td>0.44094</td>
      <td>0.30896</td>
      <td>-0.06872</td>
      <td>0.51940</td>
      <td>0.40187</td>
      <td>-0.16996</td>
      <td>0.44293</td>
      <td>...</td>
      <td>0.06903</td>
      <td>0.52625</td>
      <td>0.62221</td>
      <td>0.06903</td>
      <td>0.54653</td>
      <td>0.72183</td>
      <td>0.30450</td>
      <td>0.43704</td>
      <td>0.73247</td>
      <td>0.22491</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52685</td>
      <td>0.31279</td>
      <td>-0.06762</td>
      <td>0.44098</td>
      <td>0.30853</td>
      <td>-0.06737</td>
      <td>0.51895</td>
      <td>0.40580</td>
      <td>-0.16560</td>
      <td>0.44245</td>
      <td>...</td>
      <td>0.07167</td>
      <td>0.52631</td>
      <td>0.62216</td>
      <td>0.07167</td>
      <td>0.54634</td>
      <td>0.72161</td>
      <td>0.31094</td>
      <td>0.43701</td>
      <td>0.73240</td>
      <td>0.23368</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>281</th>
      <td>0.52640</td>
      <td>0.30708</td>
      <td>-0.05894</td>
      <td>0.44124</td>
      <td>0.30548</td>
      <td>-0.06457</td>
      <td>0.52611</td>
      <td>0.39522</td>
      <td>-0.16428</td>
      <td>0.44677</td>
      <td>...</td>
      <td>0.03973</td>
      <td>0.52824</td>
      <td>0.62316</td>
      <td>0.03973</td>
      <td>0.54999</td>
      <td>0.72612</td>
      <td>0.28484</td>
      <td>0.43792</td>
      <td>0.73271</td>
      <td>0.23692</td>
    </tr>
    <tr>
      <th>282</th>
      <td>0.52638</td>
      <td>0.30709</td>
      <td>-0.05917</td>
      <td>0.44124</td>
      <td>0.30549</td>
      <td>-0.06640</td>
      <td>0.52613</td>
      <td>0.39511</td>
      <td>-0.16465</td>
      <td>0.44673</td>
      <td>...</td>
      <td>0.03989</td>
      <td>0.52824</td>
      <td>0.62314</td>
      <td>0.03989</td>
      <td>0.54990</td>
      <td>0.72611</td>
      <td>0.28574</td>
      <td>0.43788</td>
      <td>0.73284</td>
      <td>0.23648</td>
    </tr>
    <tr>
      <th>283</th>
      <td>0.52638</td>
      <td>0.30712</td>
      <td>-0.05971</td>
      <td>0.44123</td>
      <td>0.30549</td>
      <td>-0.06761</td>
      <td>0.52612</td>
      <td>0.39510</td>
      <td>-0.16522</td>
      <td>0.44670</td>
      <td>...</td>
      <td>0.04084</td>
      <td>0.52824</td>
      <td>0.62316</td>
      <td>0.04084</td>
      <td>0.54984</td>
      <td>0.72611</td>
      <td>0.28828</td>
      <td>0.43783</td>
      <td>0.73296</td>
      <td>0.23630</td>
    </tr>
    <tr>
      <th>284</th>
      <td>0.52706</td>
      <td>0.30713</td>
      <td>-0.06036</td>
      <td>0.44127</td>
      <td>0.30548</td>
      <td>-0.06683</td>
      <td>0.52614</td>
      <td>0.39584</td>
      <td>-0.16519</td>
      <td>0.44674</td>
      <td>...</td>
      <td>0.04419</td>
      <td>0.52830</td>
      <td>0.62315</td>
      <td>0.04419</td>
      <td>0.54986</td>
      <td>0.72589</td>
      <td>0.29209</td>
      <td>0.43786</td>
      <td>0.73296</td>
      <td>0.23622</td>
    </tr>
    <tr>
      <th>285</th>
      <td>0.52719</td>
      <td>0.30714</td>
      <td>-0.05996</td>
      <td>0.44129</td>
      <td>0.30548</td>
      <td>-0.06601</td>
      <td>0.52613</td>
      <td>0.39617</td>
      <td>-0.16481</td>
      <td>0.44678</td>
      <td>...</td>
      <td>0.04351</td>
      <td>0.52844</td>
      <td>0.62349</td>
      <td>0.04351</td>
      <td>0.54992</td>
      <td>0.72589</td>
      <td>0.29165</td>
      <td>0.43786</td>
      <td>0.73312</td>
      <td>0.23885</td>
    </tr>
  </tbody>
</table>
<p>286 rows × 36 columns</p>
</div>




```python
sqaut_bad_105_3 = pd.read_csv('datacsv\\sqaut_bad_105_3.csv')
sqaut_bad_105_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50844</td>
      <td>0.30964</td>
      <td>-0.00887</td>
      <td>0.42888</td>
      <td>0.30769</td>
      <td>-0.07209</td>
      <td>0.52392</td>
      <td>0.38882</td>
      <td>-0.09763</td>
      <td>0.43944</td>
      <td>...</td>
      <td>0.13324</td>
      <td>0.50972</td>
      <td>0.60875</td>
      <td>0.13324</td>
      <td>0.52530</td>
      <td>0.70628</td>
      <td>0.35835</td>
      <td>0.42764</td>
      <td>0.74315</td>
      <td>0.14796</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50833</td>
      <td>0.30980</td>
      <td>-0.00569</td>
      <td>0.42882</td>
      <td>0.30770</td>
      <td>-0.08735</td>
      <td>0.52391</td>
      <td>0.38929</td>
      <td>-0.09123</td>
      <td>0.44100</td>
      <td>...</td>
      <td>0.10981</td>
      <td>0.50920</td>
      <td>0.60854</td>
      <td>0.10981</td>
      <td>0.52538</td>
      <td>0.70691</td>
      <td>0.33123</td>
      <td>0.42764</td>
      <td>0.74314</td>
      <td>0.17522</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50831</td>
      <td>0.30980</td>
      <td>0.00095</td>
      <td>0.42876</td>
      <td>0.30767</td>
      <td>-0.08542</td>
      <td>0.52382</td>
      <td>0.38976</td>
      <td>-0.08058</td>
      <td>0.44194</td>
      <td>...</td>
      <td>0.10298</td>
      <td>0.50898</td>
      <td>0.60800</td>
      <td>0.10298</td>
      <td>0.52557</td>
      <td>0.70717</td>
      <td>0.32357</td>
      <td>0.42764</td>
      <td>0.74285</td>
      <td>0.18062</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50829</td>
      <td>0.30980</td>
      <td>0.00444</td>
      <td>0.42870</td>
      <td>0.30764</td>
      <td>-0.08462</td>
      <td>0.52375</td>
      <td>0.39001</td>
      <td>-0.07674</td>
      <td>0.44232</td>
      <td>...</td>
      <td>0.10496</td>
      <td>0.50880</td>
      <td>0.60731</td>
      <td>0.10496</td>
      <td>0.52572</td>
      <td>0.70723</td>
      <td>0.32467</td>
      <td>0.42764</td>
      <td>0.74279</td>
      <td>0.17635</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50819</td>
      <td>0.30963</td>
      <td>0.00405</td>
      <td>0.42858</td>
      <td>0.30730</td>
      <td>-0.09336</td>
      <td>0.52357</td>
      <td>0.39004</td>
      <td>-0.08066</td>
      <td>0.44341</td>
      <td>...</td>
      <td>0.10898</td>
      <td>0.50876</td>
      <td>0.60685</td>
      <td>0.10898</td>
      <td>0.52584</td>
      <td>0.70727</td>
      <td>0.32912</td>
      <td>0.42756</td>
      <td>0.74279</td>
      <td>0.17438</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>250</th>
      <td>0.51883</td>
      <td>0.31664</td>
      <td>-0.00267</td>
      <td>0.43702</td>
      <td>0.30665</td>
      <td>-0.06007</td>
      <td>0.52736</td>
      <td>0.39583</td>
      <td>-0.09482</td>
      <td>0.44598</td>
      <td>...</td>
      <td>0.07636</td>
      <td>0.51168</td>
      <td>0.61343</td>
      <td>0.07636</td>
      <td>0.52815</td>
      <td>0.70746</td>
      <td>0.33740</td>
      <td>0.43019</td>
      <td>0.74037</td>
      <td>0.18745</td>
    </tr>
    <tr>
      <th>251</th>
      <td>0.52181</td>
      <td>0.31688</td>
      <td>0.00730</td>
      <td>0.43992</td>
      <td>0.30684</td>
      <td>-0.04762</td>
      <td>0.53020</td>
      <td>0.39622</td>
      <td>-0.07915</td>
      <td>0.44888</td>
      <td>...</td>
      <td>0.08024</td>
      <td>0.51382</td>
      <td>0.61215</td>
      <td>0.08024</td>
      <td>0.52852</td>
      <td>0.70662</td>
      <td>0.33556</td>
      <td>0.43040</td>
      <td>0.73849</td>
      <td>0.18388</td>
    </tr>
    <tr>
      <th>252</th>
      <td>0.52349</td>
      <td>0.31740</td>
      <td>0.01215</td>
      <td>0.44206</td>
      <td>0.30749</td>
      <td>-0.04748</td>
      <td>0.53206</td>
      <td>0.39681</td>
      <td>-0.08194</td>
      <td>0.45078</td>
      <td>...</td>
      <td>0.07942</td>
      <td>0.51523</td>
      <td>0.61227</td>
      <td>0.07942</td>
      <td>0.52866</td>
      <td>0.70654</td>
      <td>0.33441</td>
      <td>0.43040</td>
      <td>0.73847</td>
      <td>0.18202</td>
    </tr>
    <tr>
      <th>253</th>
      <td>0.52400</td>
      <td>0.31758</td>
      <td>0.00277</td>
      <td>0.44242</td>
      <td>0.30795</td>
      <td>-0.05997</td>
      <td>0.53279</td>
      <td>0.39687</td>
      <td>-0.09117</td>
      <td>0.45063</td>
      <td>...</td>
      <td>0.09653</td>
      <td>0.51560</td>
      <td>0.61236</td>
      <td>0.09653</td>
      <td>0.52903</td>
      <td>0.70627</td>
      <td>0.34612</td>
      <td>0.43040</td>
      <td>0.73837</td>
      <td>0.18058</td>
    </tr>
    <tr>
      <th>254</th>
      <td>0.52731</td>
      <td>0.31782</td>
      <td>0.00581</td>
      <td>0.44530</td>
      <td>0.30823</td>
      <td>-0.06388</td>
      <td>0.53569</td>
      <td>0.39714</td>
      <td>-0.08835</td>
      <td>0.45477</td>
      <td>...</td>
      <td>0.09920</td>
      <td>0.51658</td>
      <td>0.61239</td>
      <td>0.09920</td>
      <td>0.52908</td>
      <td>0.70626</td>
      <td>0.35337</td>
      <td>0.43040</td>
      <td>0.73829</td>
      <td>0.17089</td>
    </tr>
  </tbody>
</table>
<p>255 rows × 36 columns</p>
</div>




```python
sqaut_bad_135_3 = pd.read_csv('datacsv\\sqaut_bad_135_3.csv')
sqaut_bad_135_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.52357</td>
      <td>0.41829</td>
      <td>-0.11996</td>
      <td>0.45357</td>
      <td>0.40421</td>
      <td>-0.29232</td>
      <td>0.53206</td>
      <td>0.48243</td>
      <td>-0.22982</td>
      <td>0.46506</td>
      <td>...</td>
      <td>-0.09213</td>
      <td>0.50100</td>
      <td>0.61595</td>
      <td>-0.09213</td>
      <td>0.51290</td>
      <td>0.69863</td>
      <td>0.17832</td>
      <td>0.42918</td>
      <td>0.73238</td>
      <td>-0.02914</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.52427</td>
      <td>0.42708</td>
      <td>-0.18837</td>
      <td>0.45385</td>
      <td>0.41250</td>
      <td>-0.29089</td>
      <td>0.53255</td>
      <td>0.50241</td>
      <td>-0.29434</td>
      <td>0.46330</td>
      <td>...</td>
      <td>-0.09402</td>
      <td>0.50399</td>
      <td>0.61629</td>
      <td>-0.09402</td>
      <td>0.51192</td>
      <td>0.69431</td>
      <td>0.17797</td>
      <td>0.42919</td>
      <td>0.73572</td>
      <td>-0.01959</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.52428</td>
      <td>0.43739</td>
      <td>-0.17791</td>
      <td>0.45519</td>
      <td>0.42936</td>
      <td>-0.30586</td>
      <td>0.53344</td>
      <td>0.51018</td>
      <td>-0.26837</td>
      <td>0.46320</td>
      <td>...</td>
      <td>-0.08854</td>
      <td>0.50876</td>
      <td>0.61692</td>
      <td>-0.08854</td>
      <td>0.51190</td>
      <td>0.69461</td>
      <td>0.17310</td>
      <td>0.43012</td>
      <td>0.73765</td>
      <td>-0.05239</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.52459</td>
      <td>0.44186</td>
      <td>-0.20352</td>
      <td>0.45552</td>
      <td>0.43100</td>
      <td>-0.31759</td>
      <td>0.53391</td>
      <td>0.51524</td>
      <td>-0.29466</td>
      <td>0.45701</td>
      <td>...</td>
      <td>-0.04644</td>
      <td>0.51068</td>
      <td>0.61730</td>
      <td>-0.04644</td>
      <td>0.51194</td>
      <td>0.69426</td>
      <td>0.23331</td>
      <td>0.43090</td>
      <td>0.73977</td>
      <td>-0.03552</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.52552</td>
      <td>0.45498</td>
      <td>-0.19002</td>
      <td>0.45563</td>
      <td>0.44277</td>
      <td>-0.27281</td>
      <td>0.53497</td>
      <td>0.52335</td>
      <td>-0.23819</td>
      <td>0.44929</td>
      <td>...</td>
      <td>-0.11207</td>
      <td>0.51250</td>
      <td>0.61719</td>
      <td>-0.11207</td>
      <td>0.51234</td>
      <td>0.69604</td>
      <td>0.09672</td>
      <td>0.43221</td>
      <td>0.74163</td>
      <td>-0.10096</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>217</th>
      <td>0.49574</td>
      <td>0.31230</td>
      <td>0.06580</td>
      <td>0.42279</td>
      <td>0.30896</td>
      <td>-0.07942</td>
      <td>0.51546</td>
      <td>0.39320</td>
      <td>-0.02162</td>
      <td>0.44077</td>
      <td>...</td>
      <td>0.10726</td>
      <td>0.49602</td>
      <td>0.59904</td>
      <td>0.10726</td>
      <td>0.51447</td>
      <td>0.70072</td>
      <td>0.29260</td>
      <td>0.43216</td>
      <td>0.74379</td>
      <td>0.10885</td>
    </tr>
    <tr>
      <th>218</th>
      <td>0.49546</td>
      <td>0.31262</td>
      <td>0.06550</td>
      <td>0.42285</td>
      <td>0.30882</td>
      <td>-0.08050</td>
      <td>0.51578</td>
      <td>0.39305</td>
      <td>-0.02203</td>
      <td>0.44107</td>
      <td>...</td>
      <td>0.10582</td>
      <td>0.49533</td>
      <td>0.59897</td>
      <td>0.10582</td>
      <td>0.51446</td>
      <td>0.70079</td>
      <td>0.28970</td>
      <td>0.43195</td>
      <td>0.74510</td>
      <td>0.10911</td>
    </tr>
    <tr>
      <th>219</th>
      <td>0.49532</td>
      <td>0.31278</td>
      <td>0.06671</td>
      <td>0.42290</td>
      <td>0.30890</td>
      <td>-0.08150</td>
      <td>0.51583</td>
      <td>0.39319</td>
      <td>-0.01995</td>
      <td>0.44176</td>
      <td>...</td>
      <td>0.10874</td>
      <td>0.49522</td>
      <td>0.59896</td>
      <td>0.10874</td>
      <td>0.51441</td>
      <td>0.70075</td>
      <td>0.29445</td>
      <td>0.43194</td>
      <td>0.74547</td>
      <td>0.11195</td>
    </tr>
    <tr>
      <th>220</th>
      <td>0.49481</td>
      <td>0.31257</td>
      <td>0.07739</td>
      <td>0.42294</td>
      <td>0.30816</td>
      <td>-0.08420</td>
      <td>0.51534</td>
      <td>0.39331</td>
      <td>-0.00981</td>
      <td>0.44294</td>
      <td>...</td>
      <td>0.11951</td>
      <td>0.49530</td>
      <td>0.59875</td>
      <td>0.11951</td>
      <td>0.51435</td>
      <td>0.70070</td>
      <td>0.29639</td>
      <td>0.43177</td>
      <td>0.74557</td>
      <td>0.09497</td>
    </tr>
    <tr>
      <th>221</th>
      <td>0.49411</td>
      <td>0.31275</td>
      <td>0.07863</td>
      <td>0.42305</td>
      <td>0.30845</td>
      <td>-0.08452</td>
      <td>0.51472</td>
      <td>0.39341</td>
      <td>-0.01109</td>
      <td>0.44404</td>
      <td>...</td>
      <td>0.11815</td>
      <td>0.49534</td>
      <td>0.59905</td>
      <td>0.11815</td>
      <td>0.51436</td>
      <td>0.70108</td>
      <td>0.29412</td>
      <td>0.43174</td>
      <td>0.74704</td>
      <td>0.09082</td>
    </tr>
  </tbody>
</table>
<p>222 rows × 36 columns</p>
</div>




```python
sqaut_bad_155_3 = pd.read_csv('datacsv\\sqaut_bad_155_3.csv')
sqaut_bad_155_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50165</td>
      <td>0.32698</td>
      <td>0.06910</td>
      <td>0.45268</td>
      <td>0.31189</td>
      <td>-0.16112</td>
      <td>0.52625</td>
      <td>0.40291</td>
      <td>-0.01014</td>
      <td>0.46856</td>
      <td>...</td>
      <td>0.20596</td>
      <td>0.48934</td>
      <td>0.60220</td>
      <td>0.20596</td>
      <td>0.48892</td>
      <td>0.69558</td>
      <td>0.39529</td>
      <td>0.43396</td>
      <td>0.74392</td>
      <td>-0.03565</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50194</td>
      <td>0.32866</td>
      <td>0.07178</td>
      <td>0.45358</td>
      <td>0.31484</td>
      <td>-0.17738</td>
      <td>0.52650</td>
      <td>0.40457</td>
      <td>-0.01514</td>
      <td>0.47260</td>
      <td>...</td>
      <td>0.24013</td>
      <td>0.48888</td>
      <td>0.60285</td>
      <td>0.24013</td>
      <td>0.48863</td>
      <td>0.69630</td>
      <td>0.42391</td>
      <td>0.43376</td>
      <td>0.74592</td>
      <td>-0.04786</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50280</td>
      <td>0.33471</td>
      <td>0.07175</td>
      <td>0.45594</td>
      <td>0.32110</td>
      <td>-0.18135</td>
      <td>0.52648</td>
      <td>0.40768</td>
      <td>-0.01920</td>
      <td>0.48508</td>
      <td>...</td>
      <td>0.22077</td>
      <td>0.48887</td>
      <td>0.60311</td>
      <td>0.22077</td>
      <td>0.48845</td>
      <td>0.69624</td>
      <td>0.40624</td>
      <td>0.43376</td>
      <td>0.74720</td>
      <td>-0.04753</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50366</td>
      <td>0.33592</td>
      <td>0.07148</td>
      <td>0.45735</td>
      <td>0.32209</td>
      <td>-0.17794</td>
      <td>0.52651</td>
      <td>0.40940</td>
      <td>-0.02397</td>
      <td>0.48489</td>
      <td>...</td>
      <td>0.20562</td>
      <td>0.48881</td>
      <td>0.60311</td>
      <td>0.20562</td>
      <td>0.48845</td>
      <td>0.69583</td>
      <td>0.38490</td>
      <td>0.43375</td>
      <td>0.74745</td>
      <td>-0.05056</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50462</td>
      <td>0.34166</td>
      <td>0.07158</td>
      <td>0.45853</td>
      <td>0.32857</td>
      <td>-0.17150</td>
      <td>0.52652</td>
      <td>0.41167</td>
      <td>-0.02330</td>
      <td>0.49092</td>
      <td>...</td>
      <td>0.10982</td>
      <td>0.48884</td>
      <td>0.60168</td>
      <td>0.10982</td>
      <td>0.48829</td>
      <td>0.69381</td>
      <td>0.28381</td>
      <td>0.43362</td>
      <td>0.74736</td>
      <td>-0.04927</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>258</th>
      <td>0.48173</td>
      <td>0.31284</td>
      <td>0.09312</td>
      <td>0.43224</td>
      <td>0.30954</td>
      <td>-0.15098</td>
      <td>0.50493</td>
      <td>0.39443</td>
      <td>0.00180</td>
      <td>0.46325</td>
      <td>...</td>
      <td>0.22202</td>
      <td>0.48545</td>
      <td>0.60274</td>
      <td>0.22202</td>
      <td>0.49613</td>
      <td>0.69940</td>
      <td>0.37656</td>
      <td>0.43319</td>
      <td>0.74804</td>
      <td>0.01469</td>
    </tr>
    <tr>
      <th>259</th>
      <td>0.48036</td>
      <td>0.31160</td>
      <td>0.09496</td>
      <td>0.43303</td>
      <td>0.30947</td>
      <td>-0.15146</td>
      <td>0.50367</td>
      <td>0.39439</td>
      <td>0.00582</td>
      <td>0.46530</td>
      <td>...</td>
      <td>0.22248</td>
      <td>0.48557</td>
      <td>0.60276</td>
      <td>0.22248</td>
      <td>0.49637</td>
      <td>0.69947</td>
      <td>0.37640</td>
      <td>0.43334</td>
      <td>0.74797</td>
      <td>0.01436</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.47945</td>
      <td>0.31075</td>
      <td>0.09592</td>
      <td>0.43372</td>
      <td>0.30926</td>
      <td>-0.15152</td>
      <td>0.50292</td>
      <td>0.39425</td>
      <td>0.00842</td>
      <td>0.46611</td>
      <td>...</td>
      <td>0.22437</td>
      <td>0.48573</td>
      <td>0.60276</td>
      <td>0.22437</td>
      <td>0.49661</td>
      <td>0.69947</td>
      <td>0.37907</td>
      <td>0.43351</td>
      <td>0.74797</td>
      <td>0.01072</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.47950</td>
      <td>0.31216</td>
      <td>0.09176</td>
      <td>0.43320</td>
      <td>0.31009</td>
      <td>-0.15042</td>
      <td>0.50308</td>
      <td>0.39489</td>
      <td>0.00733</td>
      <td>0.46608</td>
      <td>...</td>
      <td>0.22665</td>
      <td>0.48561</td>
      <td>0.60405</td>
      <td>0.22665</td>
      <td>0.49656</td>
      <td>0.69976</td>
      <td>0.38560</td>
      <td>0.43355</td>
      <td>0.74814</td>
      <td>0.01559</td>
    </tr>
    <tr>
      <th>262</th>
      <td>0.47951</td>
      <td>0.31286</td>
      <td>0.08989</td>
      <td>0.43302</td>
      <td>0.31050</td>
      <td>-0.14897</td>
      <td>0.50311</td>
      <td>0.39534</td>
      <td>0.00691</td>
      <td>0.46584</td>
      <td>...</td>
      <td>0.22644</td>
      <td>0.48539</td>
      <td>0.60501</td>
      <td>0.22644</td>
      <td>0.49657</td>
      <td>0.70009</td>
      <td>0.38650</td>
      <td>0.43368</td>
      <td>0.74838</td>
      <td>0.01685</td>
    </tr>
  </tbody>
</table>
<p>263 rows × 36 columns</p>
</div>




```python
sqaut_bad_180_3 = pd.read_csv('datacsv\\sqaut_bad_180_3.csv')
sqaut_bad_180_3
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>LS_x</th>
      <th>LS_y</th>
      <th>LS_z</th>
      <th>RS_x</th>
      <th>RS_y</th>
      <th>RS_z</th>
      <th>LFA_x</th>
      <th>LFA_y</th>
      <th>LFA_z</th>
      <th>RFA_x</th>
      <th>...</th>
      <th>LL_z</th>
      <th>RL_x</th>
      <th>RL_y</th>
      <th>RL_z</th>
      <th>LF_x</th>
      <th>LF_y</th>
      <th>LF_z</th>
      <th>RF_x</th>
      <th>RF_y</th>
      <th>RF_z</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.50699</td>
      <td>0.35915</td>
      <td>0.14718</td>
      <td>0.50069</td>
      <td>0.34950</td>
      <td>-0.17041</td>
      <td>0.51488</td>
      <td>0.42269</td>
      <td>0.11583</td>
      <td>0.52143</td>
      <td>...</td>
      <td>0.18433</td>
      <td>0.46663</td>
      <td>0.60847</td>
      <td>0.18433</td>
      <td>0.46848</td>
      <td>0.71859</td>
      <td>0.27933</td>
      <td>0.47521</td>
      <td>0.74668</td>
      <td>-0.04214</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.50760</td>
      <td>0.36047</td>
      <td>0.14198</td>
      <td>0.50222</td>
      <td>0.35865</td>
      <td>-0.18382</td>
      <td>0.51591</td>
      <td>0.41630</td>
      <td>0.20479</td>
      <td>0.52433</td>
      <td>...</td>
      <td>0.20706</td>
      <td>0.46433</td>
      <td>0.61489</td>
      <td>0.20706</td>
      <td>0.46873</td>
      <td>0.72477</td>
      <td>0.33903</td>
      <td>0.47378</td>
      <td>0.74884</td>
      <td>0.02409</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0.50774</td>
      <td>0.36731</td>
      <td>0.13906</td>
      <td>0.50330</td>
      <td>0.36931</td>
      <td>-0.18263</td>
      <td>0.51630</td>
      <td>0.42287</td>
      <td>0.21213</td>
      <td>0.52658</td>
      <td>...</td>
      <td>0.21232</td>
      <td>0.46424</td>
      <td>0.61935</td>
      <td>0.21232</td>
      <td>0.46948</td>
      <td>0.72874</td>
      <td>0.34379</td>
      <td>0.47297</td>
      <td>0.74889</td>
      <td>0.03327</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0.50804</td>
      <td>0.37005</td>
      <td>0.13976</td>
      <td>0.50369</td>
      <td>0.37273</td>
      <td>-0.18756</td>
      <td>0.51711</td>
      <td>0.42327</td>
      <td>0.23118</td>
      <td>0.52735</td>
      <td>...</td>
      <td>0.21975</td>
      <td>0.46393</td>
      <td>0.61996</td>
      <td>0.21975</td>
      <td>0.46949</td>
      <td>0.72925</td>
      <td>0.34728</td>
      <td>0.47170</td>
      <td>0.75002</td>
      <td>0.04310</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0.50990</td>
      <td>0.37403</td>
      <td>0.14151</td>
      <td>0.50576</td>
      <td>0.37764</td>
      <td>-0.17204</td>
      <td>0.51758</td>
      <td>0.43506</td>
      <td>0.22265</td>
      <td>0.52746</td>
      <td>...</td>
      <td>0.21985</td>
      <td>0.46453</td>
      <td>0.61902</td>
      <td>0.21985</td>
      <td>0.47012</td>
      <td>0.72849</td>
      <td>0.34694</td>
      <td>0.47096</td>
      <td>0.75014</td>
      <td>-0.03132</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>260</th>
      <td>0.47023</td>
      <td>0.30962</td>
      <td>0.16249</td>
      <td>0.46680</td>
      <td>0.29804</td>
      <td>-0.18879</td>
      <td>0.46310</td>
      <td>0.38024</td>
      <td>0.24673</td>
      <td>0.46386</td>
      <td>...</td>
      <td>0.19939</td>
      <td>0.48547</td>
      <td>0.61606</td>
      <td>0.19939</td>
      <td>0.47975</td>
      <td>0.72729</td>
      <td>0.30912</td>
      <td>0.46726</td>
      <td>0.75141</td>
      <td>0.03446</td>
    </tr>
    <tr>
      <th>261</th>
      <td>0.47068</td>
      <td>0.30966</td>
      <td>0.16253</td>
      <td>0.46710</td>
      <td>0.29793</td>
      <td>-0.18887</td>
      <td>0.46373</td>
      <td>0.38024</td>
      <td>0.24655</td>
      <td>0.46404</td>
      <td>...</td>
      <td>0.20047</td>
      <td>0.48551</td>
      <td>0.61564</td>
      <td>0.20047</td>
      <td>0.47975</td>
      <td>0.72692</td>
      <td>0.30987</td>
      <td>0.46723</td>
      <td>0.75133</td>
      <td>0.03472</td>
    </tr>
    <tr>
      <th>262</th>
      <td>0.47110</td>
      <td>0.30967</td>
      <td>0.16471</td>
      <td>0.46771</td>
      <td>0.29757</td>
      <td>-0.18715</td>
      <td>0.46532</td>
      <td>0.38015</td>
      <td>0.25319</td>
      <td>0.46417</td>
      <td>...</td>
      <td>0.19861</td>
      <td>0.48545</td>
      <td>0.61548</td>
      <td>0.19861</td>
      <td>0.47941</td>
      <td>0.72637</td>
      <td>0.30457</td>
      <td>0.46725</td>
      <td>0.75107</td>
      <td>0.03406</td>
    </tr>
    <tr>
      <th>263</th>
      <td>0.47119</td>
      <td>0.30966</td>
      <td>0.16610</td>
      <td>0.46808</td>
      <td>0.29735</td>
      <td>-0.18658</td>
      <td>0.46582</td>
      <td>0.38016</td>
      <td>0.25247</td>
      <td>0.46493</td>
      <td>...</td>
      <td>0.19797</td>
      <td>0.48540</td>
      <td>0.61541</td>
      <td>0.19797</td>
      <td>0.47922</td>
      <td>0.72604</td>
      <td>0.30294</td>
      <td>0.46727</td>
      <td>0.75092</td>
      <td>0.03358</td>
    </tr>
    <tr>
      <th>264</th>
      <td>0.47108</td>
      <td>0.31034</td>
      <td>0.16605</td>
      <td>0.46807</td>
      <td>0.29787</td>
      <td>-0.18459</td>
      <td>0.46571</td>
      <td>0.37952</td>
      <td>0.26250</td>
      <td>0.46435</td>
      <td>...</td>
      <td>0.18050</td>
      <td>0.48508</td>
      <td>0.61659</td>
      <td>0.18050</td>
      <td>0.47745</td>
      <td>0.73065</td>
      <td>0.27125</td>
      <td>0.46731</td>
      <td>0.75209</td>
      <td>0.03329</td>
    </tr>
  </tbody>
</table>
<p>265 rows × 36 columns</p>
</div>




```python
# 컬럼의 이름 확인, z 값은 불필요하므로 ...
sqaut_bad_180_3.columns
```




    Index(['LS_x', 'LS_y', 'LS_z', 'RS_x', 'RS_y', 'RS_z', 'LFA_x', 'LFA_y',
           'LFA_z', 'RFA_x', 'RFA_y', 'RFA_z', 'LH_x', 'LH_y', 'LH_z', 'RH_x',
           'RH_y', 'RH_z', 'LUL_x', 'LUL_y', 'LUL_z', 'RUL_x', 'RUL_y', 'RUL_z',
           'LL_x', 'LL_y', 'LL_z', 'RL_x', 'RL_y', 'RL_z', 'LF_x', 'LF_y', 'LF_z',
           'RF_x', 'RF_y', 'RF_z'],
          dtype='object')




```python
# 이름에 '_z' 가 포함된 컬럼은 삭제한다
columns_to_drop = [col for col in sqaut_bad_180_3 if '_z' in col]
len(columns_to_drop)  # 12
```




    12




```python
# 위에서 구한 '_z'가 포함된 컬럼명을 사용하여 DF에서 해당 컬럼 삭제
sqaut_hand0_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand25_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand45_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand60_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand90_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand105_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand135_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand155_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_hand180_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_0_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_25_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_45_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_60_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_90_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_105_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_135_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_155_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_180_0.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand0_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand25_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand45_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand60_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand90_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand105_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand135_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand155_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand180_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_0_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_25_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_45_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_60_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_90_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_105_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_135_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_155_1.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_180_1	.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand0_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand25_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand45_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand60_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand90_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand105_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand135_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand155_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand180_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_0_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_25_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_45_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_60_2	.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_90_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_105_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_135_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_155_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_180_2.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand0_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand25_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand45_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand60_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand90_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand105_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand135_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand155_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_hand180_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_0_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_25_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_45_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_60_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_90_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_105_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_135_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_155_3.drop(columns_to_drop, axis=1, inplace=True)
sqaut_bad_180_3.drop(columns_to_drop, axis=1, inplace=True)

len(sqaut_bad_155_3.columns), len(sqaut_bad_180_3.columns)
```




    (24, 24)




```python
# Sliding Window 방식으로 Sequence 생성
arr_sqaut_hand0_0 = sqaut_hand0_0.values
arr_sqaut_hand25_0 = sqaut_hand25_0.values
arr_sqaut_hand45_0 = sqaut_hand45_0.values
arr_sqaut_hand60_0 = sqaut_hand60_0.values
arr_sqaut_hand90_0 = sqaut_hand90_0.values
arr_sqaut_hand105_0 = sqaut_hand105_0.values
arr_sqaut_hand135_0 = sqaut_hand135_0.values
arr_sqaut_hand155_0 = sqaut_hand155_0.values
arr_sqaut_hand180_0 = sqaut_hand180_0.values
arr_sqaut_0_0 = sqaut_0_0.values
arr_sqaut_25_0 = sqaut_25_0.values
arr_sqaut_45_0 = sqaut_45_0.values
arr_sqaut_60_0 = sqaut_60_0.values
arr_sqaut_90_0 = sqaut_90_0.values
arr_sqaut_105_0 = sqaut_105_0.values
arr_sqaut_135_0 = sqaut_135_0.values
arr_sqaut_155_0 = sqaut_155_0.values
arr_sqaut_180_0 = sqaut_180_0.values
arr_sqaut_bad_hand0_1 = sqaut_bad_hand0_1.values
arr_sqaut_bad_hand25_1 = sqaut_bad_hand25_1.values
arr_sqaut_bad_hand45_1 = sqaut_bad_hand45_1.values
arr_sqaut_bad_hand60_1 = sqaut_bad_hand60_1.values
arr_sqaut_bad_hand90_1 = sqaut_bad_hand90_1.values
arr_sqaut_bad_hand105_1 = sqaut_bad_hand105_1.values
arr_sqaut_bad_hand135_1 = sqaut_bad_hand135_1.values
arr_sqaut_bad_hand155_1 = sqaut_bad_hand155_1.values
arr_sqaut_bad_hand180_1 = sqaut_bad_hand180_1.values
arr_sqaut_bad_0_1 = sqaut_bad_0_1.values
arr_sqaut_bad_25_1 = sqaut_bad_25_1.values
arr_sqaut_bad_45_1 = sqaut_bad_45_1.values
arr_sqaut_bad_60_1 = sqaut_bad_60_1.values
arr_sqaut_bad_90_1 = sqaut_bad_90_1.values
arr_sqaut_bad_105_1 = sqaut_bad_105_1.values
arr_sqaut_bad_135_1 = sqaut_bad_135_1.values
arr_sqaut_bad_155_1 = sqaut_bad_155_1.values
arr_sqaut_bad_180_1 = sqaut_bad_180_1.values
arr_sqaut_bad_hand0_2 = sqaut_bad_hand0_2.values
arr_sqaut_bad_hand25_2 = sqaut_bad_hand25_2.values
arr_sqaut_bad_hand45_2 = sqaut_bad_hand45_2.values
arr_sqaut_bad_hand60_2 = sqaut_bad_hand60_2.values
arr_sqaut_bad_hand90_2 = sqaut_bad_hand90_2.values
arr_sqaut_bad_hand105_2 = sqaut_bad_hand105_2.values
arr_sqaut_bad_hand135_2 = sqaut_bad_hand135_2.values
arr_sqaut_bad_hand155_2 = sqaut_bad_hand155_2.values
arr_sqaut_bad_hand180_2 = sqaut_bad_hand180_2.values
arr_sqaut_bad_0_2 = sqaut_bad_0_2.values
arr_sqaut_bad_25_2 = sqaut_bad_25_2.values
arr_sqaut_bad_45_2 = sqaut_bad_45_2.values
arr_sqaut_bad_60_2 = sqaut_bad_60_2.values
arr_sqaut_bad_90_2 = sqaut_bad_90_2.values
arr_sqaut_bad_105_2 = sqaut_bad_105_2.values
arr_sqaut_bad_135_2 = sqaut_bad_135_2.values
arr_sqaut_bad_155_2 = sqaut_bad_155_2.values
arr_sqaut_bad_180_2 = sqaut_bad_180_2.values
arr_sqaut_bad_hand0_3 = sqaut_bad_hand0_3.values
arr_sqaut_bad_hand25_3 = sqaut_bad_hand25_3.values
arr_sqaut_bad_hand45_3 = sqaut_bad_hand45_3.values
arr_sqaut_bad_hand60_3 = sqaut_bad_hand60_3.values
arr_sqaut_bad_hand90_3 = sqaut_bad_hand90_3.values
arr_sqaut_bad_hand105_3 = sqaut_bad_hand105_3.values
arr_sqaut_bad_hand135_3 = sqaut_bad_hand135_3.values
arr_sqaut_bad_hand155_3 = sqaut_bad_hand155_3.values
arr_sqaut_bad_hand180_3 = sqaut_bad_hand180_3.values
arr_sqaut_bad_0_3 = sqaut_bad_0_3.values
arr_sqaut_bad_25_3 = sqaut_bad_25_3.values
arr_sqaut_bad_45_3 = sqaut_bad_45_3.values
arr_sqaut_bad_60_3 = sqaut_bad_60_3.values
arr_sqaut_bad_90_3 = sqaut_bad_90_3.values
arr_sqaut_bad_105_3 = sqaut_bad_105_3.values
arr_sqaut_bad_135_3 = sqaut_bad_135_3.values
arr_sqaut_bad_155_3 = sqaut_bad_155_3.values
arr_sqaut_bad_180_3 = sqaut_bad_180_3.values
```


```python
# 스쿼트 데이터를 시퀀스로 구성
seq_len = 30
arr_sqaut_hand0_0_X = []
for i in range(len(arr_sqaut_hand0_0) - seq_len):
    arr_sqaut_hand0_0_X.append(arr_sqaut_hand0_0[i:i + seq_len])
arr_sqaut_hand0_0_seq = np.array(arr_sqaut_hand0_0_X)
arr_sqaut_hand0_0_seq.shape   # (205, 30, 24)
```




    (205, 30, 24)




```python
seq_len = 30
arr_sqaut_hand25_0_X = []
for i in range(len(arr_sqaut_hand25_0) - seq_len):
    arr_sqaut_hand25_0_X.append(arr_sqaut_hand25_0[i:i + seq_len])
arr_sqaut_hand25_0_seq = np.array(arr_sqaut_hand25_0_X)
arr_sqaut_hand25_0_seq.shape  
```




    (425, 30, 24)




```python
seq_len = 30
arr_sqaut_hand45_0_X = []
for i in range(len(arr_sqaut_hand45_0) - seq_len):
    arr_sqaut_hand45_0_X.append(arr_sqaut_hand45_0[i:i + seq_len])
arr_sqaut_hand45_0_seq = np.array(arr_sqaut_hand45_0_X)
arr_sqaut_hand45_0_seq.shape 
```




    (278, 30, 24)




```python
seq_len = 30
arr_sqaut_hand60_0_X = []
for i in range(len(arr_sqaut_hand60_0) - seq_len):
    arr_sqaut_hand60_0_X.append(arr_sqaut_hand60_0[i:i + seq_len])
arr_sqaut_hand60_0_seq = np.array(arr_sqaut_hand60_0_X)
arr_sqaut_hand60_0_seq.shape 
```




    (270, 30, 24)




```python
seq_len = 30
arr_sqaut_hand90_0_X = []
for i in range(len(arr_sqaut_hand90_0) - seq_len):
    arr_sqaut_hand90_0_X.append(arr_sqaut_hand90_0[i:i + seq_len])
arr_sqaut_hand90_0_seq = np.array(arr_sqaut_hand90_0_X)
arr_sqaut_hand90_0_seq.shape 
```




    (264, 30, 24)




```python
seq_len = 30
arr_sqaut_hand105_0_X = []
for i in range(len(arr_sqaut_hand105_0) - seq_len):
    arr_sqaut_hand105_0_X.append(arr_sqaut_hand105_0[i:i + seq_len])
arr_sqaut_hand105_0_seq = np.array(arr_sqaut_hand105_0_X)
arr_sqaut_hand105_0_seq.shape 
```




    (270, 30, 24)




```python
seq_len = 30
arr_sqaut_hand135_0_X = []
for i in range(len(arr_sqaut_hand135_0) - seq_len):
    arr_sqaut_hand135_0_X.append(arr_sqaut_hand135_0[i:i + seq_len])
arr_sqaut_hand135_0_seq = np.array(arr_sqaut_hand135_0_X)
arr_sqaut_hand135_0_seq.shape 
```




    (278, 30, 24)




```python
seq_len = 30
arr_sqaut_hand155_0_X = []
for i in range(len(arr_sqaut_hand155_0) - seq_len):
    arr_sqaut_hand155_0_X.append(arr_sqaut_hand155_0[i:i + seq_len])
arr_sqaut_hand155_0_seq = np.array(arr_sqaut_hand155_0_X)
arr_sqaut_hand155_0_seq.shape 
```




    (425, 30, 24)




```python
seq_len = 30
arr_sqaut_hand180_0_X = []
for i in range(len(arr_sqaut_hand180_0) - seq_len):
    arr_sqaut_hand180_0_X.append(arr_sqaut_hand180_0[i:i + seq_len])
arr_sqaut_hand180_0_seq = np.array(arr_sqaut_hand180_0_X)
arr_sqaut_hand180_0_seq.shape 
```




    (205, 30, 24)




```python
seq_len = 30
arr_sqaut_0_0_X = []
for i in range(len(arr_sqaut_0_0) - seq_len):
    arr_sqaut_0_0_X.append(arr_sqaut_0_0[i:i + seq_len])
arr_sqaut_0_0_seq = np.array(arr_sqaut_0_0_X)
arr_sqaut_0_0_seq.shape 
```




    (295, 30, 24)




```python
seq_len = 30
arr_sqaut_25_0_X = []
for i in range(len(arr_sqaut_25_0) - seq_len):
    arr_sqaut_25_0_X.append(arr_sqaut_25_0[i:i + seq_len])
arr_sqaut_25_0_seq = np.array(arr_sqaut_25_0_X)
arr_sqaut_25_0_seq.shape 
```




    (423, 30, 24)




```python
seq_len = 30
arr_sqaut_45_0_X = []
for i in range(len(arr_sqaut_45_0) - seq_len):
    arr_sqaut_45_0_X.append(arr_sqaut_45_0[i:i + seq_len])
arr_sqaut_45_0_seq = np.array(arr_sqaut_45_0_X)
arr_sqaut_45_0_seq.shape 
```




    (316, 30, 24)




```python
seq_len = 30
arr_sqaut_60_0_X = []
for i in range(len(arr_sqaut_60_0) - seq_len):
    arr_sqaut_60_0_X.append(arr_sqaut_60_0[i:i + seq_len])
arr_sqaut_60_0_seq = np.array(arr_sqaut_60_0_X)
arr_sqaut_60_0_seq.shape 
```




    (378, 30, 24)




```python
seq_len = 30
arr_sqaut_90_0_X = []
for i in range(len(arr_sqaut_90_0) - seq_len):
    arr_sqaut_90_0_X.append(arr_sqaut_90_0[i:i + seq_len])
arr_sqaut_90_0_seq = np.array(arr_sqaut_90_0_X)
arr_sqaut_90_0_seq.shape
```




    (261, 30, 24)




```python
seq_len = 30
arr_sqaut_105_0_X = []
for i in range(len(arr_sqaut_105_0) - seq_len):
    arr_sqaut_105_0_X.append(arr_sqaut_105_0[i:i + seq_len])
arr_sqaut_105_0_seq = np.array(arr_sqaut_105_0_X)
arr_sqaut_105_0_seq.shape 
```




    (378, 30, 24)




```python
seq_len = 30
arr_sqaut_135_0_X = []
for i in range(len(arr_sqaut_135_0) - seq_len):
    arr_sqaut_135_0_X.append(arr_sqaut_135_0[i:i + seq_len])
arr_sqaut_135_0_seq = np.array(arr_sqaut_135_0_X)
arr_sqaut_135_0_seq.shape 
```




    (316, 30, 24)




```python
seq_len = 30
arr_sqaut_155_0_X = []
for i in range(len(arr_sqaut_155_0) - seq_len):
    arr_sqaut_155_0_X.append(arr_sqaut_155_0[i:i + seq_len])
arr_sqaut_155_0_seq = np.array(arr_sqaut_155_0_X)
arr_sqaut_155_0_seq.shape 
```




    (423, 30, 24)




```python
seq_len = 30
arr_sqaut_180_0_X = []
for i in range(len(arr_sqaut_180_0) - seq_len):
    arr_sqaut_180_0_X.append(arr_sqaut_180_0[i:i + seq_len])
arr_sqaut_180_0_seq = np.array(arr_sqaut_180_0_X)
arr_sqaut_180_0_seq.shape 
```




    (376, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand0_1_X = []
for i in range(len(arr_sqaut_bad_hand0_1) - seq_len):
    arr_sqaut_bad_hand0_1_X.append(arr_sqaut_bad_hand0_1[i:i + seq_len])
arr_sqaut_bad_hand0_1_seq = np.array(arr_sqaut_bad_hand0_1_X)
arr_sqaut_bad_hand0_1_seq.shape 
```




    (267, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand25_1_X = []
for i in range(len(arr_sqaut_bad_hand25_1) - seq_len):
    arr_sqaut_bad_hand25_1_X.append(arr_sqaut_bad_hand25_1[i:i + seq_len])
arr_sqaut_bad_hand25_1_seq = np.array(arr_sqaut_bad_hand25_1_X)
arr_sqaut_bad_hand25_1_seq.shape
```




    (254, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand45_1_X = []
for i in range(len(arr_sqaut_bad_hand45_1) - seq_len):
    arr_sqaut_bad_hand45_1_X.append(arr_sqaut_bad_hand45_1[i:i + seq_len])
arr_sqaut_bad_hand45_1_seq = np.array(arr_sqaut_bad_hand45_1_X)
arr_sqaut_bad_hand45_1_seq.shape
```




    (281, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand60_1_X = []
for i in range(len(arr_sqaut_bad_hand60_1) - seq_len):
    arr_sqaut_bad_hand60_1_X.append(arr_sqaut_bad_hand60_1[i:i + seq_len])
arr_sqaut_bad_hand60_1_seq = np.array(arr_sqaut_bad_hand60_1_X)
arr_sqaut_bad_hand60_1_seq.shape
```




    (293, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand90_1_X = []
for i in range(len(arr_sqaut_bad_hand90_1) - seq_len):
    arr_sqaut_bad_hand90_1_X.append(arr_sqaut_bad_hand90_1[i:i + seq_len])
arr_sqaut_bad_hand90_1_seq = np.array(arr_sqaut_bad_hand90_1_X)
arr_sqaut_bad_hand90_1_seq.shape
```




    (317, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand105_1_X = []
for i in range(len(arr_sqaut_bad_hand105_1) - seq_len):
    arr_sqaut_bad_hand105_1_X.append(arr_sqaut_bad_hand105_1[i:i + seq_len])
arr_sqaut_bad_hand105_1_seq = np.array(arr_sqaut_bad_hand105_1_X)
arr_sqaut_bad_hand105_1_seq.shape
```




    (293, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand135_1_X = []
for i in range(len(arr_sqaut_bad_hand135_1) - seq_len):
    arr_sqaut_bad_hand135_1_X.append(arr_sqaut_bad_hand135_1[i:i + seq_len])
arr_sqaut_bad_hand135_1_seq = np.array(arr_sqaut_bad_hand135_1_X)
arr_sqaut_bad_hand135_1_seq.shape
```




    (281, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand155_1_X = []
for i in range(len(arr_sqaut_bad_hand155_1) - seq_len):
    arr_sqaut_bad_hand155_1_X.append(arr_sqaut_bad_hand155_1[i:i + seq_len])
arr_sqaut_bad_hand155_1_seq = np.array(arr_sqaut_bad_hand155_1_X)
arr_sqaut_bad_hand155_1_seq.shape
```




    (254, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand180_1_X = []
for i in range(len(arr_sqaut_bad_hand180_1) - seq_len):
    arr_sqaut_bad_hand180_1_X.append(arr_sqaut_bad_hand180_1[i:i + seq_len])
arr_sqaut_bad_hand180_1_seq = np.array(arr_sqaut_bad_hand180_1_X)
arr_sqaut_bad_hand180_1_seq.shape
```




    (267, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_0_1_X = []
for i in range(len(arr_sqaut_bad_0_1) - seq_len):
    arr_sqaut_bad_0_1_X.append(arr_sqaut_bad_0_1[i:i + seq_len])
arr_sqaut_bad_0_1_seq = np.array(arr_sqaut_bad_0_1_X)
arr_sqaut_bad_0_1_seq.shape
```




    (316, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_25_1_X = []
for i in range(len(arr_sqaut_bad_25_1) - seq_len):
    arr_sqaut_bad_25_1_X.append(arr_sqaut_bad_25_1[i:i + seq_len])
arr_sqaut_bad_25_1_seq = np.array(arr_sqaut_bad_25_1_X)
arr_sqaut_bad_25_1_seq.shape
```




    (297, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_45_1_X = []
for i in range(len(arr_sqaut_bad_45_1) - seq_len):
    arr_sqaut_bad_45_1_X.append(arr_sqaut_bad_45_1[i:i + seq_len])
arr_sqaut_bad_45_1_seq = np.array(arr_sqaut_bad_45_1_X)
arr_sqaut_bad_45_1_seq.shape
```




    (301, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_60_1_X = []
for i in range(len(arr_sqaut_bad_60_1) - seq_len):
    arr_sqaut_bad_60_1_X.append(arr_sqaut_bad_60_1[i:i + seq_len])
arr_sqaut_bad_60_1_seq = np.array(arr_sqaut_bad_60_1_X)
arr_sqaut_bad_60_1_seq.shape
```




    (308, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_90_1_X = []
for i in range(len(arr_sqaut_bad_90_1) - seq_len):
    arr_sqaut_bad_90_1_X.append(arr_sqaut_bad_90_1[i:i + seq_len])
arr_sqaut_bad_90_1_seq = np.array(arr_sqaut_bad_90_1_X)
arr_sqaut_bad_90_1_seq.shape
```




    (316, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_105_1_X = []
for i in range(len(arr_sqaut_bad_105_1) - seq_len):
    arr_sqaut_bad_105_1_X.append(arr_sqaut_bad_105_1[i:i + seq_len])
arr_sqaut_bad_105_1_seq = np.array(arr_sqaut_bad_105_1_X)
arr_sqaut_bad_105_1_seq.shape
```




    (308, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_135_1_X = []
for i in range(len(arr_sqaut_bad_135_1) - seq_len):
    arr_sqaut_bad_135_1_X.append(arr_sqaut_bad_135_1[i:i + seq_len])
arr_sqaut_bad_135_1_seq = np.array(arr_sqaut_bad_135_1_X)
arr_sqaut_bad_135_1_seq.shape
```




    (301, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_155_1_X = []
for i in range(len(arr_sqaut_bad_155_1) - seq_len):
    arr_sqaut_bad_155_1_X.append(arr_sqaut_bad_155_1[i:i + seq_len])
arr_sqaut_bad_155_1_seq = np.array(arr_sqaut_bad_155_1_X)
arr_sqaut_bad_155_1_seq.shape
```




    (297, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_180_1_X = []
for i in range(len(arr_sqaut_bad_180_1) - seq_len):
    arr_sqaut_bad_180_1_X.append(arr_sqaut_bad_180_1[i:i + seq_len])
arr_sqaut_bad_180_1_seq = np.array(arr_sqaut_bad_180_1_X)
arr_sqaut_bad_180_1_seq.shape
```




    (316, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand0_2_X = []
for i in range(len(arr_sqaut_bad_hand0_2) - seq_len):
    arr_sqaut_bad_hand0_2_X.append(arr_sqaut_bad_hand0_2[i:i + seq_len])
arr_sqaut_bad_hand0_2_seq = np.array(arr_sqaut_bad_hand0_2_X)
arr_sqaut_bad_hand0_2_seq.shape
```




    (203, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand25_2_X = []
for i in range(len(arr_sqaut_bad_hand25_2) - seq_len):
    arr_sqaut_bad_hand25_2_X.append(arr_sqaut_bad_hand25_2[i:i + seq_len])
arr_sqaut_bad_hand25_2_seq = np.array(arr_sqaut_bad_hand25_2_X)
arr_sqaut_bad_hand25_2_seq.shape
```




    (253, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand45_2_X = []
for i in range(len(arr_sqaut_bad_hand45_2) - seq_len):
    arr_sqaut_bad_hand45_2_X.append(arr_sqaut_bad_hand45_2[i:i + seq_len])
arr_sqaut_bad_hand45_2_seq = np.array(arr_sqaut_bad_hand45_2_X)
arr_sqaut_bad_hand25_2_seq.shape
```




    (253, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand60_2_X = []
for i in range(len(arr_sqaut_bad_hand60_2) - seq_len):
    arr_sqaut_bad_hand60_2_X.append(arr_sqaut_bad_hand60_2[i:i + seq_len])
arr_sqaut_bad_hand60_2_seq = np.array(arr_sqaut_bad_hand60_2_X)
arr_sqaut_bad_hand60_2_seq.shape
```




    (218, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand90_2_X = []
for i in range(len(arr_sqaut_bad_hand90_2) - seq_len):
    arr_sqaut_bad_hand90_2_X.append(arr_sqaut_bad_hand90_2[i:i + seq_len])
arr_sqaut_bad_hand90_2_seq = np.array(arr_sqaut_bad_hand90_2_X)
arr_sqaut_bad_hand90_2_seq.shape
```




    (213, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand105_2_X = []
for i in range(len(arr_sqaut_bad_hand105_2) - seq_len):
    arr_sqaut_bad_hand105_2_X.append(arr_sqaut_bad_hand105_2[i:i + seq_len])
arr_sqaut_bad_hand105_2_seq = np.array(arr_sqaut_bad_hand105_2_X)
arr_sqaut_bad_hand105_2_seq.shape
```




    (218, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand135_2_X = []
for i in range(len(arr_sqaut_bad_hand135_2) - seq_len):
    arr_sqaut_bad_hand135_2_X.append(arr_sqaut_bad_hand135_2[i:i + seq_len])
arr_sqaut_bad_hand135_2_seq = np.array(arr_sqaut_bad_hand135_2_X)
arr_sqaut_bad_hand135_2_seq.shape
```




    (213, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand155_2_X = []
for i in range(len(arr_sqaut_bad_hand155_2) - seq_len):
    arr_sqaut_bad_hand155_2_X.append(arr_sqaut_bad_hand155_2[i:i + seq_len])
arr_sqaut_bad_hand155_2_seq = np.array(arr_sqaut_bad_hand155_2_X)
arr_sqaut_bad_hand155_2_seq.shape
```




    (253, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand180_2_X = []
for i in range(len(arr_sqaut_bad_hand180_2) - seq_len):
    arr_sqaut_bad_hand180_2_X.append(arr_sqaut_bad_hand180_2[i:i + seq_len])
arr_sqaut_bad_hand180_2_seq = np.array(arr_sqaut_bad_hand180_2_X)
arr_sqaut_bad_hand180_2_seq.shape
```




    (203, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_0_2_X = []
for i in range(len(arr_sqaut_bad_0_2) - seq_len):
    arr_sqaut_bad_0_2_X.append(arr_sqaut_bad_0_2[i:i + seq_len])
arr_sqaut_bad_0_2_seq = np.array(arr_sqaut_bad_0_2_X)
arr_sqaut_bad_0_2_seq.shape
```




    (255, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_25_2_X = []
for i in range(len(arr_sqaut_bad_25_2) - seq_len):
    arr_sqaut_bad_25_2_X.append(arr_sqaut_bad_25_2[i:i + seq_len])
arr_sqaut_bad_25_2_seq = np.array(arr_sqaut_bad_25_2_X)
arr_sqaut_bad_25_2_seq.shape
```




    (213, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_45_2_X = []
for i in range(len(arr_sqaut_bad_45_2) - seq_len):
    arr_sqaut_bad_45_2_X.append(arr_sqaut_bad_45_2[i:i + seq_len])
arr_sqaut_bad_45_2_seq = np.array(arr_sqaut_bad_45_2_X)
arr_sqaut_bad_45_2_seq.shape
```




    (232, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_60_2_X = []
for i in range(len(arr_sqaut_bad_60_2) - seq_len):
    arr_sqaut_bad_60_2_X.append(arr_sqaut_bad_60_2[i:i + seq_len])
arr_sqaut_bad_60_2_seq = np.array(arr_sqaut_bad_60_2_X)
arr_sqaut_bad_60_2_seq.shape
```




    (201, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_90_2_X = []
for i in range(len(arr_sqaut_bad_90_2) - seq_len):
    arr_sqaut_bad_90_2_X.append(arr_sqaut_bad_90_2[i:i + seq_len])
arr_sqaut_bad_90_2_seq = np.array(arr_sqaut_bad_90_2_X)
arr_sqaut_bad_90_2_seq.shape
```




    (181, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_105_2_X = []
for i in range(len(arr_sqaut_bad_105_2) - seq_len):
    arr_sqaut_bad_105_2_X.append(arr_sqaut_bad_105_2[i:i + seq_len])
arr_sqaut_bad_105_2_seq = np.array(arr_sqaut_bad_105_2_X)
arr_sqaut_bad_105_2_seq.shape
```




    (201, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_135_2_X = []
for i in range(len(arr_sqaut_bad_135_2) - seq_len):
    arr_sqaut_bad_135_2_X.append(arr_sqaut_bad_135_2[i:i + seq_len])
arr_sqaut_bad_135_2_seq = np.array(arr_sqaut_bad_135_2_X)
arr_sqaut_bad_135_2_seq.shape
```




    (232, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_155_2_X = []
for i in range(len(arr_sqaut_bad_155_2) - seq_len):
    arr_sqaut_bad_155_2_X.append(arr_sqaut_bad_155_2[i:i + seq_len])
arr_sqaut_bad_155_2_seq = np.array(arr_sqaut_bad_155_2_X)
arr_sqaut_bad_155_2_seq.shape
```




    (213, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_180_2_X = []
for i in range(len(arr_sqaut_bad_180_2) - seq_len):
    arr_sqaut_bad_180_2_X.append(arr_sqaut_bad_180_2[i:i + seq_len])
arr_sqaut_bad_180_2_seq = np.array(arr_sqaut_bad_180_2_X)
arr_sqaut_bad_180_2_seq.shape
```




    (255, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand0_3_X = []
for i in range(len(arr_sqaut_bad_hand0_3) - seq_len):
    arr_sqaut_bad_hand0_3_X.append(arr_sqaut_bad_hand0_3[i:i + seq_len])
arr_sqaut_bad_hand0_3_seq = np.array(arr_sqaut_bad_hand0_3_X)
arr_sqaut_bad_hand0_3_seq.shape
```




    (233, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand25_3_X = []
for i in range(len(arr_sqaut_bad_hand25_3) - seq_len):
    arr_sqaut_bad_hand25_3_X.append(arr_sqaut_bad_hand25_3[i:i + seq_len])
arr_sqaut_bad_hand25_3_seq = np.array(arr_sqaut_bad_hand25_3_X)
arr_sqaut_bad_hand25_3_seq.shape
```




    (312, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand45_3_X = []
for i in range(len(arr_sqaut_bad_hand45_3) - seq_len):
    arr_sqaut_bad_hand45_3_X.append(arr_sqaut_bad_hand45_3[i:i + seq_len])
arr_sqaut_bad_hand45_3_seq = np.array(arr_sqaut_bad_hand45_3_X)
arr_sqaut_bad_hand45_3_seq.shape
```




    (255, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand60_3_X = []
for i in range(len(arr_sqaut_bad_hand60_3) - seq_len):
    arr_sqaut_bad_hand60_3_X.append(arr_sqaut_bad_hand60_3[i:i + seq_len])
arr_sqaut_bad_hand60_3_seq = np.array(arr_sqaut_bad_hand60_3_X)
arr_sqaut_bad_hand60_3_seq.shape
```




    (293, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand90_3_X = []
for i in range(len(arr_sqaut_bad_hand90_3) - seq_len):
    arr_sqaut_bad_hand90_3_X.append(arr_sqaut_bad_hand90_3[i:i + seq_len])
arr_sqaut_bad_hand90_3_seq = np.array(arr_sqaut_bad_hand90_3_X)
arr_sqaut_bad_hand90_3_seq.shape
```




    (303, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand105_3_X = []
for i in range(len(arr_sqaut_bad_hand105_3) - seq_len):
    arr_sqaut_bad_hand105_3_X.append(arr_sqaut_bad_hand105_3[i:i + seq_len])
arr_sqaut_bad_hand105_3_seq = np.array(arr_sqaut_bad_hand105_3_X)
arr_sqaut_bad_hand105_3_seq.shape
```




    (293, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand135_3_X = []
for i in range(len(arr_sqaut_bad_hand135_3) - seq_len):
    arr_sqaut_bad_hand135_3_X.append(arr_sqaut_bad_hand135_3[i:i + seq_len])
arr_sqaut_bad_hand135_3_seq = np.array(arr_sqaut_bad_hand135_3_X)
arr_sqaut_bad_hand135_3_seq.shape
```




    (255, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand155_3_X = []
for i in range(len(arr_sqaut_bad_hand155_3) - seq_len):
    arr_sqaut_bad_hand155_3_X.append(arr_sqaut_bad_hand155_3[i:i + seq_len])
arr_sqaut_bad_hand155_3_seq = np.array(arr_sqaut_bad_hand155_3_X)
arr_sqaut_bad_hand155_3_seq.shape
```




    (312, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_hand180_3_X = []
for i in range(len(arr_sqaut_bad_hand180_3) - seq_len):
    arr_sqaut_bad_hand180_3_X.append(arr_sqaut_bad_hand180_3[i:i + seq_len])
arr_sqaut_bad_hand180_3_seq = np.array(arr_sqaut_bad_hand180_3_X)
arr_sqaut_bad_hand180_3_seq.shape
```




    (233, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_0_3_X = []
for i in range(len(arr_sqaut_bad_0_3) - seq_len):
    arr_sqaut_bad_0_3_X.append(arr_sqaut_bad_0_3[i:i + seq_len])
arr_sqaut_bad_0_3_seq = np.array(arr_sqaut_bad_0_3_X)
arr_sqaut_bad_0_3_seq.shape
```




    (235, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_25_3_X = []
for i in range(len(arr_sqaut_bad_25_3) - seq_len):
    arr_sqaut_bad_25_3_X.append(arr_sqaut_bad_25_3[i:i + seq_len])
arr_sqaut_bad_25_3_seq = np.array(arr_sqaut_bad_25_3_X)
arr_sqaut_bad_25_3_seq.shape
```




    (233, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_45_3_X = []
for i in range(len(arr_sqaut_bad_45_3) - seq_len):
    arr_sqaut_bad_45_3_X.append(arr_sqaut_bad_45_3[i:i + seq_len])
arr_sqaut_bad_45_3_seq = np.array(arr_sqaut_bad_45_3_X)
arr_sqaut_bad_45_3_seq.shape
```




    (192, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_60_3_X = []
for i in range(len(arr_sqaut_bad_60_3) - seq_len):
    arr_sqaut_bad_60_3_X.append(arr_sqaut_bad_60_3[i:i + seq_len])
arr_sqaut_bad_60_3_seq = np.array(arr_sqaut_bad_60_3_X)
arr_sqaut_bad_60_3_seq.shape
```




    (225, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_90_3_X = []
for i in range(len(arr_sqaut_bad_90_3) - seq_len):
    arr_sqaut_bad_90_3_X.append(arr_sqaut_bad_90_3[i:i + seq_len])
arr_sqaut_bad_90_3_seq = np.array(arr_sqaut_bad_90_3_X)
arr_sqaut_bad_90_3_seq.shape
```




    (256, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_105_3_X = []
for i in range(len(arr_sqaut_bad_105_3) - seq_len):
    arr_sqaut_bad_105_3_X.append(arr_sqaut_bad_105_3[i:i + seq_len])
arr_sqaut_bad_105_3_seq = np.array(arr_sqaut_bad_105_3_X)
arr_sqaut_bad_105_3_seq.shape
```




    (225, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_135_3_X = []
for i in range(len(arr_sqaut_bad_135_3) - seq_len):
    arr_sqaut_bad_135_3_X.append(arr_sqaut_bad_135_3[i:i + seq_len])
arr_sqaut_bad_135_3_seq = np.array(arr_sqaut_bad_135_3_X)
arr_sqaut_bad_135_3_seq.shape
```




    (192, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_155_3_X = []
for i in range(len(arr_sqaut_bad_155_3) - seq_len):
    arr_sqaut_bad_155_3_X.append(arr_sqaut_bad_155_3[i:i + seq_len])
arr_sqaut_bad_155_3_seq = np.array(arr_sqaut_bad_155_3_X)
arr_sqaut_bad_155_3_seq.shape
```




    (233, 30, 24)




```python
seq_len = 30
arr_sqaut_bad_180_3_X = []
for i in range(len(arr_sqaut_bad_180_3) - seq_len):
    arr_sqaut_bad_180_3_X.append(arr_sqaut_bad_180_3[i:i + seq_len])
arr_sqaut_bad_180_3_seq = np.array(arr_sqaut_bad_180_3_X)
arr_sqaut_bad_180_3_seq.shape
```




    (235, 30, 24)




```python
# 스쿼트 번호 별로 Sequence를 하나로 합친다
sqaut_0_seq = np.concatenate((arr_sqaut_hand0_0_seq,
arr_sqaut_hand25_0_seq,
arr_sqaut_hand45_0_seq,
arr_sqaut_hand60_0_seq,
arr_sqaut_hand90_0_seq,
arr_sqaut_hand105_0_seq,
arr_sqaut_hand135_0_seq,
arr_sqaut_hand155_0_seq,
arr_sqaut_hand180_0_seq,
arr_sqaut_0_0_seq,
arr_sqaut_25_0_seq,
arr_sqaut_45_0_seq,
arr_sqaut_60_0_seq,
arr_sqaut_90_0_seq,
arr_sqaut_105_0_seq,
arr_sqaut_135_0_seq,
arr_sqaut_155_0_seq,
arr_sqaut_180_0_seq), axis=0)
sqaut_0_seq.shape  # (5786, 30, 24)
```




    (5786, 30, 24)




```python
sqaut_1_seq = np.concatenate((arr_sqaut_bad_hand0_1_seq,
arr_sqaut_bad_hand25_1_seq,
arr_sqaut_bad_hand45_1_seq,
arr_sqaut_bad_hand60_1_seq,
arr_sqaut_bad_hand90_1_seq,
arr_sqaut_bad_hand105_1_seq,
arr_sqaut_bad_hand135_1_seq,
arr_sqaut_bad_hand155_1_seq,
arr_sqaut_bad_hand180_1_seq,
arr_sqaut_bad_0_1_seq,
arr_sqaut_bad_25_1_seq,
arr_sqaut_bad_45_1_seq,
arr_sqaut_bad_60_1_seq,
arr_sqaut_bad_90_1_seq,
arr_sqaut_bad_105_1_seq,
arr_sqaut_bad_135_1_seq,
arr_sqaut_bad_155_1_seq,
arr_sqaut_bad_180_1_seq), axis=0)
sqaut_1_seq.shape   
```




    (5267, 30, 24)




```python
sqaut_2_seq = np.concatenate((arr_sqaut_bad_hand0_2_seq,
arr_sqaut_bad_hand25_2_seq,
arr_sqaut_bad_hand45_2_seq,
arr_sqaut_bad_hand60_2_seq,
arr_sqaut_bad_hand90_2_seq,
arr_sqaut_bad_hand105_2_seq,
arr_sqaut_bad_hand135_2_seq,
arr_sqaut_bad_hand155_2_seq,
arr_sqaut_bad_hand180_2_seq,
arr_sqaut_bad_0_2_seq,
arr_sqaut_bad_25_2_seq,
arr_sqaut_bad_45_2_seq,
arr_sqaut_bad_60_2_seq,
arr_sqaut_bad_90_2_seq,
arr_sqaut_bad_105_2_seq,
arr_sqaut_bad_135_2_seq,
arr_sqaut_bad_155_2_seq,
arr_sqaut_bad_180_2_seq), axis=0)
sqaut_2_seq.shape   
```




    (3970, 30, 24)




```python
sqaut_3_seq = np.concatenate((arr_sqaut_bad_hand0_3_seq,
arr_sqaut_bad_hand25_3_seq,
arr_sqaut_bad_hand45_3_seq,
arr_sqaut_bad_hand60_3_seq,
arr_sqaut_bad_hand90_3_seq,
arr_sqaut_bad_hand105_3_seq,
arr_sqaut_bad_hand135_3_seq,
arr_sqaut_bad_hand155_3_seq,
arr_sqaut_bad_hand180_3_seq,
arr_sqaut_bad_0_3_seq,
arr_sqaut_bad_25_3_seq,
arr_sqaut_bad_45_3_seq,
arr_sqaut_bad_60_3_seq,
arr_sqaut_bad_90_3_seq,
arr_sqaut_bad_105_3_seq,
arr_sqaut_bad_135_3_seq,
arr_sqaut_bad_155_3_seq,
arr_sqaut_bad_180_3_seq), axis=0)
sqaut_3_seq.shape   
```




    (4515, 30, 24)




```python
# seq에 대한 Label을 준비한다
sqaut_0_labels = np.zeros(len(sqaut_0_seq)) 
len(sqaut_0_labels)   

sqaut_1_labels = np.ones(len(sqaut_1_seq))
len(sqaut_1_labels)

sqaut_2_labels = np.full(len(sqaut_2_seq), 2)
len(sqaut_2_labels)

sqaut_3_labels = np.full(len(sqaut_3_seq), 3)
len(sqaut_3_labels)
```




    4515




```python
# 학습용 데이터를 합쳐서 total_X 생성
# Label를 합쳐서 train_y 생성
total_X = np.concatenate((sqaut_0_seq, sqaut_1_seq, sqaut_2_seq, sqaut_3_seq), axis=0)
total_y = np.concatenate((sqaut_0_labels, sqaut_1_labels, sqaut_2_labels, sqaut_3_labels), axis=0)

total_X.shape,   total_y.shape    
```




    ((19538, 30, 24), (19538,))




```python
!pip install scikit-learn
```

    Requirement already satisfied: scikit-learn in c:\users\basicuser\anaconda3\envs\pytorch_env\lib\site-packages (1.5.2)
    Requirement already satisfied: numpy>=1.19.5 in c:\users\basicuser\anaconda3\envs\pytorch_env\lib\site-packages (from scikit-learn) (1.26.4)
    Requirement already satisfied: scipy>=1.6.0 in c:\users\basicuser\anaconda3\envs\pytorch_env\lib\site-packages (from scikit-learn) (1.13.1)
    Requirement already satisfied: joblib>=1.2.0 in c:\users\basicuser\anaconda3\envs\pytorch_env\lib\site-packages (from scikit-learn) (1.4.2)
    Requirement already satisfied: threadpoolctl>=3.1.0 in c:\users\basicuser\anaconda3\envs\pytorch_env\lib\site-packages (from scikit-learn) (3.5.0)
    


```python
# total_X, total_y 데이터를 학습용과 검증용으로 분리한다
from sklearn.model_selection import train_test_split
```


```python
train_X, test_X, train_y, test_y = train_test_split(total_X, total_y, test_size=0.2, random_state=0)
train_X.shape, test_X.shape, train_y.shape, test_y.shape
```




    ((15630, 30, 24), (3908, 30, 24), (15630,), (3908,))




```python
# Label 데이터가 정확한지 테스트
unique, counts = np.unique(total_y, return_counts=True)
unique, counts    # array([5786, 5267, 3970, 4515], dtype=int64))
```




    (array([0., 1., 2., 3.]), array([5786, 5267, 3970, 4515], dtype=int64))




```python
!pip install tensorflow
```

## LSTM 신경망 구성 및 학습


```python
import numpy as np
import pandas as pd
import tensorflow as tf
from sklearn.preprocessing import StandardScaler
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Input, LSTM, Dense, Dropout
import random as rn

rn.seed(0)
np.random.seed(0)
tf.random.set_seed(3)

model = Sequential([
    Input(shape=(seq_len, 24)),
    LSTM(256, return_sequences=True),    
    Dropout(0.4),    
    LSTM(128, return_sequences=True),    
    Dropout(0.3),                        
    LSTM(64, return_sequences=True),     
    Dropout(0.3),
    LSTM(32, return_sequences=True),     
    Dropout(0.3),
    LSTM(16, return_sequences=False),
    Dropout(0.3),
    Dense(4, activation='softmax') # 다중분류시 activation은 softmax output3개면 3으로면경
])

# 모델 컴파일
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy']) #  loss = sparse_categorical_crossentropy 라벨숫자로

model.summary()
```

    Model: "sequential_6"
    _________________________________________________________________
     Layer (type)                Output Shape              Param #   
    =================================================================
     lstm_24 (LSTM)              (None, 30, 256)           287744    
                                                                     
     dropout_24 (Dropout)        (None, 30, 256)           0         
                                                                     
     lstm_25 (LSTM)              (None, 30, 128)           197120    
                                                                     
     dropout_25 (Dropout)        (None, 30, 128)           0         
                                                                     
     lstm_26 (LSTM)              (None, 30, 64)            49408     
                                                                     
     dropout_26 (Dropout)        (None, 30, 64)            0         
                                                                     
     lstm_27 (LSTM)              (None, 30, 32)            12416     
                                                                     
     dropout_27 (Dropout)        (None, 30, 32)            0         
                                                                     
     lstm_28 (LSTM)              (None, 16)                3136      
                                                                     
     dropout_28 (Dropout)        (None, 16)                0         
                                                                     
     dense_6 (Dense)             (None, 4)                 68        
                                                                     
    =================================================================
    Total params: 549,892
    Trainable params: 549,892
    Non-trainable params: 0
    _________________________________________________________________
    


```python
import tensorflow as tf
from tensorflow.keras.callbacks import EarlyStopping, ModelCheckpoint

# EarlyStopping 설정
early_stopping = EarlyStopping(
    monitor='val_loss',  # 모니터링할 지표
    patience=15,          # 개선되지 않더라도 몇 epoch을 더 지켜볼지
    verbose=1,           # 조기 종료 시 출력 메시지
    restore_best_weights=True # 가장 좋은 성능의 가중치를 복원
)

checkpoint = ModelCheckpoint(
    filepath='datakeras\\sqaut_model_checkpoint3.keras', # 모델이 저장될 경로(*.keras 요구됨)
    monitor='val_loss',             # 모니터링할 지표(지표가 상승할 때만 파일에 저장됨)
    save_best_only=True,            # 가장 좋은 성능의 모델만 저장
    verbose=1
)
```


```python
# 모델 학습
hist = model.fit(train_X, train_y, epochs=10000, batch_size=32, validation_data=(test_X, test_y), 
verbose=1, callbacks=[early_stopping, checkpoint])
```

    Epoch 1/10000
    489/489 [==============================] - ETA: 0s - loss: 1.2841 - accuracy: 0.3690
    Epoch 1: val_loss improved from inf to 1.13973, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 25s 41ms/step - loss: 1.2841 - accuracy: 0.3690 - val_loss: 1.1397 - val_accuracy: 0.4839
    Epoch 2/10000
    489/489 [==============================] - ETA: 0s - loss: 1.0682 - accuracy: 0.5269
    Epoch 2: val_loss improved from 1.13973 to 0.92859, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 20s 40ms/step - loss: 1.0682 - accuracy: 0.5269 - val_loss: 0.9286 - val_accuracy: 0.6067
    Epoch 3/10000
    489/489 [==============================] - ETA: 0s - loss: 0.9347 - accuracy: 0.5937
    Epoch 3: val_loss improved from 0.92859 to 0.68346, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 19s 39ms/step - loss: 0.9347 - accuracy: 0.5937 - val_loss: 0.6835 - val_accuracy: 0.7009
    Epoch 4/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.7589 - accuracy: 0.6724
    Epoch 4: val_loss improved from 0.68346 to 0.64897, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.7589 - accuracy: 0.6724 - val_loss: 0.6490 - val_accuracy: 0.7098
    Epoch 5/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.6018 - accuracy: 0.7421
    Epoch 5: val_loss improved from 0.64897 to 0.54236, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.6016 - accuracy: 0.7422 - val_loss: 0.5424 - val_accuracy: 0.7526
    Epoch 6/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.4938 - accuracy: 0.7947
    Epoch 6: val_loss improved from 0.54236 to 0.47301, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.4938 - accuracy: 0.7948 - val_loss: 0.4730 - val_accuracy: 0.7945
    Epoch 7/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.4449 - accuracy: 0.8177
    Epoch 7: val_loss improved from 0.47301 to 0.32290, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.4447 - accuracy: 0.8179 - val_loss: 0.3229 - val_accuracy: 0.8588
    Epoch 8/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.3715 - accuracy: 0.8535
    Epoch 8: val_loss did not improve from 0.32290
    489/489 [==============================] - 19s 38ms/step - loss: 0.3714 - accuracy: 0.8535 - val_loss: 0.3920 - val_accuracy: 0.8475
    Epoch 9/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.3406 - accuracy: 0.8703
    Epoch 9: val_loss improved from 0.32290 to 0.26522, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 20s 40ms/step - loss: 0.3404 - accuracy: 0.8704 - val_loss: 0.2652 - val_accuracy: 0.8820
    Epoch 10/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.2762 - accuracy: 0.8944
    Epoch 10: val_loss did not improve from 0.26522
    489/489 [==============================] - 19s 38ms/step - loss: 0.2761 - accuracy: 0.8944 - val_loss: 0.2849 - val_accuracy: 0.8785
    Epoch 11/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.2547 - accuracy: 0.9068
    Epoch 11: val_loss improved from 0.26522 to 0.14004, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.2546 - accuracy: 0.9068 - val_loss: 0.1400 - val_accuracy: 0.9506
    Epoch 12/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.2348 - accuracy: 0.9133
    Epoch 12: val_loss did not improve from 0.14004
    489/489 [==============================] - 18s 36ms/step - loss: 0.2348 - accuracy: 0.9133 - val_loss: 0.2512 - val_accuracy: 0.8797
    Epoch 13/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.2252 - accuracy: 0.9154
    Epoch 13: val_loss improved from 0.14004 to 0.12267, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 36ms/step - loss: 0.2251 - accuracy: 0.9154 - val_loss: 0.1227 - val_accuracy: 0.9557
    Epoch 14/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1991 - accuracy: 0.9259
    Epoch 14: val_loss did not improve from 0.12267
    489/489 [==============================] - 18s 36ms/step - loss: 0.1991 - accuracy: 0.9259 - val_loss: 0.1408 - val_accuracy: 0.9432
    Epoch 15/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.2084 - accuracy: 0.9235
    Epoch 15: val_loss did not improve from 0.12267
    489/489 [==============================] - 18s 37ms/step - loss: 0.2085 - accuracy: 0.9234 - val_loss: 0.2563 - val_accuracy: 0.9043
    Epoch 16/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1866 - accuracy: 0.9324
    Epoch 16: val_loss improved from 0.12267 to 0.08664, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.1866 - accuracy: 0.9324 - val_loss: 0.0866 - val_accuracy: 0.9690
    Epoch 17/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.1748 - accuracy: 0.9339
    Epoch 17: val_loss did not improve from 0.08664
    489/489 [==============================] - 18s 36ms/step - loss: 0.1752 - accuracy: 0.9338 - val_loss: 0.1588 - val_accuracy: 0.9424
    Epoch 18/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1749 - accuracy: 0.9358
    Epoch 18: val_loss improved from 0.08664 to 0.07045, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 38ms/step - loss: 0.1749 - accuracy: 0.9358 - val_loss: 0.0704 - val_accuracy: 0.9680
    Epoch 19/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.1583 - accuracy: 0.9435
    Epoch 19: val_loss did not improve from 0.07045
    489/489 [==============================] - 18s 37ms/step - loss: 0.1582 - accuracy: 0.9435 - val_loss: 0.1084 - val_accuracy: 0.9532
    Epoch 20/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.1879 - accuracy: 0.9321
    Epoch 20: val_loss did not improve from 0.07045
    489/489 [==============================] - 19s 39ms/step - loss: 0.1878 - accuracy: 0.9322 - val_loss: 0.0963 - val_accuracy: 0.9626
    Epoch 21/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1716 - accuracy: 0.9381
    Epoch 21: val_loss did not improve from 0.07045
    489/489 [==============================] - 19s 39ms/step - loss: 0.1716 - accuracy: 0.9381 - val_loss: 0.1534 - val_accuracy: 0.9383
    Epoch 22/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1169 - accuracy: 0.9563
    Epoch 22: val_loss did not improve from 0.07045
    489/489 [==============================] - 18s 37ms/step - loss: 0.1169 - accuracy: 0.9563 - val_loss: 0.0879 - val_accuracy: 0.9662
    Epoch 23/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1409 - accuracy: 0.9496
    Epoch 23: val_loss did not improve from 0.07045
    489/489 [==============================] - 18s 36ms/step - loss: 0.1409 - accuracy: 0.9496 - val_loss: 0.0712 - val_accuracy: 0.9693
    Epoch 24/10000
    487/489 [============================>.] - ETA: 0s - loss: 0.1300 - accuracy: 0.9534
    Epoch 24: val_loss improved from 0.07045 to 0.06871, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.1299 - accuracy: 0.9534 - val_loss: 0.0687 - val_accuracy: 0.9724
    Epoch 25/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.1242 - accuracy: 0.9546
    Epoch 25: val_loss improved from 0.06871 to 0.06020, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 19s 39ms/step - loss: 0.1242 - accuracy: 0.9546 - val_loss: 0.0602 - val_accuracy: 0.9772
    Epoch 26/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0950 - accuracy: 0.9646
    Epoch 26: val_loss improved from 0.06020 to 0.05085, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 17s 34ms/step - loss: 0.0950 - accuracy: 0.9646 - val_loss: 0.0508 - val_accuracy: 0.9816
    Epoch 27/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.1489 - accuracy: 0.9467
    Epoch 27: val_loss did not improve from 0.05085
    489/489 [==============================] - 16s 32ms/step - loss: 0.1488 - accuracy: 0.9467 - val_loss: 0.0682 - val_accuracy: 0.9752
    Epoch 28/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1179 - accuracy: 0.9609
    Epoch 28: val_loss did not improve from 0.05085
    489/489 [==============================] - 16s 33ms/step - loss: 0.1179 - accuracy: 0.9609 - val_loss: 0.0573 - val_accuracy: 0.9780
    Epoch 29/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1000 - accuracy: 0.9631
    Epoch 29: val_loss did not improve from 0.05085
    489/489 [==============================] - 18s 37ms/step - loss: 0.1000 - accuracy: 0.9631 - val_loss: 0.0563 - val_accuracy: 0.9734
    Epoch 30/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.1033 - accuracy: 0.9632
    Epoch 30: val_loss did not improve from 0.05085
    489/489 [==============================] - 18s 37ms/step - loss: 0.1034 - accuracy: 0.9631 - val_loss: 0.0528 - val_accuracy: 0.9772
    Epoch 31/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1037 - accuracy: 0.9630
    Epoch 31: val_loss improved from 0.05085 to 0.04135, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.1037 - accuracy: 0.9630 - val_loss: 0.0413 - val_accuracy: 0.9836
    Epoch 32/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0846 - accuracy: 0.9697
    Epoch 32: val_loss improved from 0.04135 to 0.03207, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 17s 35ms/step - loss: 0.0846 - accuracy: 0.9697 - val_loss: 0.0321 - val_accuracy: 0.9869
    Epoch 33/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0984 - accuracy: 0.9650
    Epoch 33: val_loss did not improve from 0.03207
    489/489 [==============================] - 17s 36ms/step - loss: 0.0983 - accuracy: 0.9651 - val_loss: 0.0506 - val_accuracy: 0.9762
    Epoch 34/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0964 - accuracy: 0.9653
    Epoch 34: val_loss did not improve from 0.03207
    489/489 [==============================] - 18s 36ms/step - loss: 0.0964 - accuracy: 0.9653 - val_loss: 0.0706 - val_accuracy: 0.9711
    Epoch 35/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0787 - accuracy: 0.9715
    Epoch 35: val_loss did not improve from 0.03207
    489/489 [==============================] - 17s 36ms/step - loss: 0.0787 - accuracy: 0.9715 - val_loss: 0.0449 - val_accuracy: 0.9857
    Epoch 36/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0862 - accuracy: 0.9686
    Epoch 36: val_loss did not improve from 0.03207
    489/489 [==============================] - 18s 36ms/step - loss: 0.0861 - accuracy: 0.9686 - val_loss: 0.0350 - val_accuracy: 0.9841
    Epoch 37/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0889 - accuracy: 0.9688
    Epoch 37: val_loss did not improve from 0.03207
    489/489 [==============================] - 18s 36ms/step - loss: 0.0889 - accuracy: 0.9688 - val_loss: 0.0975 - val_accuracy: 0.9621
    Epoch 38/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0906 - accuracy: 0.9686
    Epoch 38: val_loss did not improve from 0.03207
    489/489 [==============================] - 17s 35ms/step - loss: 0.0906 - accuracy: 0.9687 - val_loss: 0.1407 - val_accuracy: 0.9458
    Epoch 39/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0839 - accuracy: 0.9714
    Epoch 39: val_loss did not improve from 0.03207
    489/489 [==============================] - 19s 38ms/step - loss: 0.0840 - accuracy: 0.9714 - val_loss: 0.0340 - val_accuracy: 0.9836
    Epoch 40/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0770 - accuracy: 0.9719
    Epoch 40: val_loss did not improve from 0.03207
    489/489 [==============================] - 18s 36ms/step - loss: 0.0770 - accuracy: 0.9719 - val_loss: 0.0493 - val_accuracy: 0.9846
    Epoch 41/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0738 - accuracy: 0.9750
    Epoch 41: val_loss did not improve from 0.03207
    489/489 [==============================] - 18s 36ms/step - loss: 0.0738 - accuracy: 0.9750 - val_loss: 0.0480 - val_accuracy: 0.9780
    Epoch 42/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0905 - accuracy: 0.9676
    Epoch 42: val_loss did not improve from 0.03207
    489/489 [==============================] - 18s 36ms/step - loss: 0.0905 - accuracy: 0.9676 - val_loss: 0.0516 - val_accuracy: 0.9788
    Epoch 43/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1043 - accuracy: 0.9662
    Epoch 43: val_loss improved from 0.03207 to 0.03132, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 17s 35ms/step - loss: 0.1043 - accuracy: 0.9662 - val_loss: 0.0313 - val_accuracy: 0.9875
    Epoch 44/10000
    487/489 [============================>.] - ETA: 0s - loss: 0.0611 - accuracy: 0.9779
    Epoch 44: val_loss improved from 0.03132 to 0.02895, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 36ms/step - loss: 0.0611 - accuracy: 0.9779 - val_loss: 0.0289 - val_accuracy: 0.9877
    Epoch 45/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0901 - accuracy: 0.9709
    Epoch 45: val_loss did not improve from 0.02895
    489/489 [==============================] - 18s 37ms/step - loss: 0.0901 - accuracy: 0.9709 - val_loss: 0.1818 - val_accuracy: 0.9417
    Epoch 46/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0655 - accuracy: 0.9758
    Epoch 46: val_loss did not improve from 0.02895
    489/489 [==============================] - 19s 38ms/step - loss: 0.0655 - accuracy: 0.9758 - val_loss: 0.1753 - val_accuracy: 0.9363
    Epoch 47/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0843 - accuracy: 0.9740
    Epoch 47: val_loss did not improve from 0.02895
    489/489 [==============================] - 17s 35ms/step - loss: 0.0843 - accuracy: 0.9740 - val_loss: 0.0543 - val_accuracy: 0.9795
    Epoch 48/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0509 - accuracy: 0.9814
    Epoch 48: val_loss improved from 0.02895 to 0.02105, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 17s 35ms/step - loss: 0.0508 - accuracy: 0.9814 - val_loss: 0.0211 - val_accuracy: 0.9913
    Epoch 49/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0761 - accuracy: 0.9742
    Epoch 49: val_loss did not improve from 0.02105
    489/489 [==============================] - 17s 35ms/step - loss: 0.0761 - accuracy: 0.9742 - val_loss: 0.0278 - val_accuracy: 0.9875
    Epoch 50/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0628 - accuracy: 0.9765
    Epoch 50: val_loss improved from 0.02105 to 0.02011, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.0628 - accuracy: 0.9765 - val_loss: 0.0201 - val_accuracy: 0.9939
    Epoch 51/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0633 - accuracy: 0.9775
    Epoch 51: val_loss did not improve from 0.02011
    489/489 [==============================] - 17s 35ms/step - loss: 0.0633 - accuracy: 0.9775 - val_loss: 0.0519 - val_accuracy: 0.9795
    Epoch 52/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0645 - accuracy: 0.9761
    Epoch 52: val_loss did not improve from 0.02011
    489/489 [==============================] - 19s 39ms/step - loss: 0.0645 - accuracy: 0.9761 - val_loss: 0.0460 - val_accuracy: 0.9826
    Epoch 53/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0535 - accuracy: 0.9816
    Epoch 53: val_loss did not improve from 0.02011
    489/489 [==============================] - 18s 37ms/step - loss: 0.0534 - accuracy: 0.9816 - val_loss: 0.0274 - val_accuracy: 0.9882
    Epoch 54/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0590 - accuracy: 0.9806
    Epoch 54: val_loss did not improve from 0.02011
    489/489 [==============================] - 18s 36ms/step - loss: 0.0590 - accuracy: 0.9806 - val_loss: 0.0319 - val_accuracy: 0.9862
    Epoch 55/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0627 - accuracy: 0.9794
    Epoch 55: val_loss improved from 0.02011 to 0.01985, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.0628 - accuracy: 0.9794 - val_loss: 0.0199 - val_accuracy: 0.9926
    Epoch 56/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0920 - accuracy: 0.9703
    Epoch 56: val_loss did not improve from 0.01985
    489/489 [==============================] - 18s 37ms/step - loss: 0.0919 - accuracy: 0.9703 - val_loss: 0.0212 - val_accuracy: 0.9949
    Epoch 57/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0497 - accuracy: 0.9832
    Epoch 57: val_loss improved from 0.01985 to 0.01590, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 36ms/step - loss: 0.0497 - accuracy: 0.9832 - val_loss: 0.0159 - val_accuracy: 0.9936
    Epoch 58/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0466 - accuracy: 0.9841
    Epoch 58: val_loss did not improve from 0.01590
    489/489 [==============================] - 19s 38ms/step - loss: 0.0467 - accuracy: 0.9841 - val_loss: 0.0344 - val_accuracy: 0.9862
    Epoch 59/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0648 - accuracy: 0.9791
    Epoch 59: val_loss did not improve from 0.01590
    489/489 [==============================] - 18s 37ms/step - loss: 0.0648 - accuracy: 0.9791 - val_loss: 0.0378 - val_accuracy: 0.9872
    Epoch 60/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0711 - accuracy: 0.9768
    Epoch 60: val_loss did not improve from 0.01590
    489/489 [==============================] - 19s 38ms/step - loss: 0.0712 - accuracy: 0.9768 - val_loss: 0.0876 - val_accuracy: 0.9701
    Epoch 61/10000
    487/489 [============================>.] - ETA: 0s - loss: 0.0332 - accuracy: 0.9891
    Epoch 61: val_loss did not improve from 0.01590
    489/489 [==============================] - 17s 35ms/step - loss: 0.0331 - accuracy: 0.9891 - val_loss: 0.0187 - val_accuracy: 0.9923
    Epoch 62/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0623 - accuracy: 0.9790
    Epoch 62: val_loss did not improve from 0.01590
    489/489 [==============================] - 17s 36ms/step - loss: 0.0623 - accuracy: 0.9790 - val_loss: 0.0289 - val_accuracy: 0.9877
    Epoch 63/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0348 - accuracy: 0.9874
    Epoch 63: val_loss did not improve from 0.01590
    489/489 [==============================] - 17s 36ms/step - loss: 0.0348 - accuracy: 0.9874 - val_loss: 0.0197 - val_accuracy: 0.9910
    Epoch 64/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0648 - accuracy: 0.9771
    Epoch 64: val_loss did not improve from 0.01590
    489/489 [==============================] - 17s 35ms/step - loss: 0.0648 - accuracy: 0.9771 - val_loss: 0.0297 - val_accuracy: 0.9903
    Epoch 65/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0476 - accuracy: 0.9837
    Epoch 65: val_loss did not improve from 0.01590
    489/489 [==============================] - 17s 35ms/step - loss: 0.0476 - accuracy: 0.9837 - val_loss: 0.0546 - val_accuracy: 0.9813
    Epoch 66/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0549 - accuracy: 0.9804
    Epoch 66: val_loss improved from 0.01590 to 0.01056, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 17s 34ms/step - loss: 0.0549 - accuracy: 0.9804 - val_loss: 0.0106 - val_accuracy: 0.9969
    Epoch 67/10000
    489/489 [==============================] - ETA: 0s - loss: 0.2844 - accuracy: 0.8884
    Epoch 67: val_loss did not improve from 0.01056
    489/489 [==============================] - 17s 35ms/step - loss: 0.2844 - accuracy: 0.8884 - val_loss: 0.7116 - val_accuracy: 0.7132
    Epoch 68/10000
    489/489 [==============================] - ETA: 0s - loss: 0.3753 - accuracy: 0.8559
    Epoch 68: val_loss did not improve from 0.01056
    489/489 [==============================] - 17s 34ms/step - loss: 0.3753 - accuracy: 0.8559 - val_loss: 0.1073 - val_accuracy: 0.9545
    Epoch 69/10000
    489/489 [==============================] - ETA: 0s - loss: 0.1608 - accuracy: 0.9402
    Epoch 69: val_loss did not improve from 0.01056
    489/489 [==============================] - 18s 36ms/step - loss: 0.1608 - accuracy: 0.9402 - val_loss: 0.0685 - val_accuracy: 0.9731
    Epoch 70/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.1051 - accuracy: 0.9601
    Epoch 70: val_loss did not improve from 0.01056
    489/489 [==============================] - 18s 37ms/step - loss: 0.1051 - accuracy: 0.9601 - val_loss: 0.0579 - val_accuracy: 0.9762
    Epoch 71/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0926 - accuracy: 0.9676
    Epoch 71: val_loss did not improve from 0.01056
    489/489 [==============================] - 19s 39ms/step - loss: 0.0926 - accuracy: 0.9676 - val_loss: 0.0532 - val_accuracy: 0.9739
    Epoch 72/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0713 - accuracy: 0.9752
    Epoch 72: val_loss did not improve from 0.01056
    489/489 [==============================] - 18s 38ms/step - loss: 0.0713 - accuracy: 0.9752 - val_loss: 0.0334 - val_accuracy: 0.9867
    Epoch 73/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0688 - accuracy: 0.9768
    Epoch 73: val_loss did not improve from 0.01056
    489/489 [==============================] - 18s 36ms/step - loss: 0.0688 - accuracy: 0.9768 - val_loss: 0.0283 - val_accuracy: 0.9885
    Epoch 74/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0491 - accuracy: 0.9830
    Epoch 74: val_loss did not improve from 0.01056
    489/489 [==============================] - 18s 38ms/step - loss: 0.0490 - accuracy: 0.9830 - val_loss: 0.3208 - val_accuracy: 0.9230
    Epoch 75/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0695 - accuracy: 0.9779
    Epoch 75: val_loss did not improve from 0.01056
    489/489 [==============================] - 18s 36ms/step - loss: 0.0695 - accuracy: 0.9779 - val_loss: 0.0334 - val_accuracy: 0.9852
    Epoch 76/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0938 - accuracy: 0.9693
    Epoch 76: val_loss did not improve from 0.01056
    489/489 [==============================] - 16s 32ms/step - loss: 0.0938 - accuracy: 0.9694 - val_loss: 0.0943 - val_accuracy: 0.9747
    Epoch 77/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0371 - accuracy: 0.9883
    Epoch 77: val_loss did not improve from 0.01056
    489/489 [==============================] - 18s 37ms/step - loss: 0.0372 - accuracy: 0.9883 - val_loss: 0.0266 - val_accuracy: 0.9857
    Epoch 78/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0467 - accuracy: 0.9842
    Epoch 78: val_loss improved from 0.01056 to 0.00885, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 37ms/step - loss: 0.0467 - accuracy: 0.9842 - val_loss: 0.0089 - val_accuracy: 0.9972
    Epoch 79/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0446 - accuracy: 0.9849
    Epoch 79: val_loss improved from 0.00885 to 0.00787, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 17s 34ms/step - loss: 0.0446 - accuracy: 0.9849 - val_loss: 0.0079 - val_accuracy: 0.9982
    Epoch 80/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0426 - accuracy: 0.9860
    Epoch 80: val_loss did not improve from 0.00787
    489/489 [==============================] - 16s 34ms/step - loss: 0.0426 - accuracy: 0.9860 - val_loss: 0.0109 - val_accuracy: 0.9982
    Epoch 81/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0438 - accuracy: 0.9851
    Epoch 81: val_loss did not improve from 0.00787
    489/489 [==============================] - 16s 32ms/step - loss: 0.0437 - accuracy: 0.9852 - val_loss: 0.0226 - val_accuracy: 0.9887
    Epoch 82/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0413 - accuracy: 0.9867
    Epoch 82: val_loss did not improve from 0.00787
    489/489 [==============================] - 16s 33ms/step - loss: 0.0413 - accuracy: 0.9868 - val_loss: 0.0089 - val_accuracy: 0.9985
    Epoch 83/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0843 - accuracy: 0.9766
    Epoch 83: val_loss did not improve from 0.00787
    489/489 [==============================] - 18s 37ms/step - loss: 0.0843 - accuracy: 0.9766 - val_loss: 0.0179 - val_accuracy: 0.9916
    Epoch 84/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0281 - accuracy: 0.9907
    Epoch 84: val_loss did not improve from 0.00787
    489/489 [==============================] - 17s 35ms/step - loss: 0.0281 - accuracy: 0.9907 - val_loss: 0.0141 - val_accuracy: 0.9939
    Epoch 85/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0382 - accuracy: 0.9866
    Epoch 85: val_loss did not improve from 0.00787
    489/489 [==============================] - 16s 33ms/step - loss: 0.0382 - accuracy: 0.9866 - val_loss: 0.1810 - val_accuracy: 0.9501
    Epoch 86/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0363 - accuracy: 0.9883
    Epoch 86: val_loss did not improve from 0.00787
    489/489 [==============================] - 16s 33ms/step - loss: 0.0363 - accuracy: 0.9883 - val_loss: 0.0163 - val_accuracy: 0.9905
    Epoch 87/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0648 - accuracy: 0.9796
    Epoch 87: val_loss did not improve from 0.00787
    489/489 [==============================] - 17s 34ms/step - loss: 0.0648 - accuracy: 0.9796 - val_loss: 0.0161 - val_accuracy: 0.9936
    Epoch 88/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0339 - accuracy: 0.9889
    Epoch 88: val_loss did not improve from 0.00787
    489/489 [==============================] - 17s 34ms/step - loss: 0.0338 - accuracy: 0.9889 - val_loss: 0.0128 - val_accuracy: 0.9949
    Epoch 89/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0288 - accuracy: 0.9901
    Epoch 89: val_loss improved from 0.00787 to 0.00553, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 17s 35ms/step - loss: 0.0288 - accuracy: 0.9901 - val_loss: 0.0055 - val_accuracy: 0.9987
    Epoch 90/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0495 - accuracy: 0.9834
    Epoch 90: val_loss did not improve from 0.00553
    489/489 [==============================] - 16s 34ms/step - loss: 0.0495 - accuracy: 0.9834 - val_loss: 0.0085 - val_accuracy: 0.9985
    Epoch 91/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0267 - accuracy: 0.9911
    Epoch 91: val_loss did not improve from 0.00553
    489/489 [==============================] - 17s 34ms/step - loss: 0.0267 - accuracy: 0.9911 - val_loss: 0.0093 - val_accuracy: 0.9959
    Epoch 92/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0367 - accuracy: 0.9885
    Epoch 92: val_loss did not improve from 0.00553
    489/489 [==============================] - 18s 36ms/step - loss: 0.0367 - accuracy: 0.9885 - val_loss: 0.0135 - val_accuracy: 0.9944
    Epoch 93/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0461 - accuracy: 0.9853
    Epoch 93: val_loss did not improve from 0.00553
    489/489 [==============================] - 17s 35ms/step - loss: 0.0461 - accuracy: 0.9853 - val_loss: 0.0199 - val_accuracy: 0.9900
    Epoch 94/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0365 - accuracy: 0.9880
    Epoch 94: val_loss did not improve from 0.00553
    489/489 [==============================] - 17s 35ms/step - loss: 0.0365 - accuracy: 0.9880 - val_loss: 0.0081 - val_accuracy: 0.9974
    Epoch 95/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0827 - accuracy: 0.9765
    Epoch 95: val_loss did not improve from 0.00553
    489/489 [==============================] - 16s 34ms/step - loss: 0.0827 - accuracy: 0.9765 - val_loss: 0.0088 - val_accuracy: 0.9967
    Epoch 96/10000
    487/489 [============================>.] - ETA: 0s - loss: 0.0247 - accuracy: 0.9922
    Epoch 96: val_loss did not improve from 0.00553
    489/489 [==============================] - 18s 36ms/step - loss: 0.0246 - accuracy: 0.9923 - val_loss: 0.0101 - val_accuracy: 0.9967
    Epoch 97/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0359 - accuracy: 0.9887
    Epoch 97: val_loss did not improve from 0.00553
    489/489 [==============================] - 17s 34ms/step - loss: 0.0359 - accuracy: 0.9887 - val_loss: 0.1025 - val_accuracy: 0.9680
    Epoch 98/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0399 - accuracy: 0.9880
    Epoch 98: val_loss did not improve from 0.00553
    489/489 [==============================] - 17s 35ms/step - loss: 0.0404 - accuracy: 0.9878 - val_loss: 0.0584 - val_accuracy: 0.9713
    Epoch 99/10000
    487/489 [============================>.] - ETA: 0s - loss: 0.0297 - accuracy: 0.9906
    Epoch 99: val_loss did not improve from 0.00553
    489/489 [==============================] - 17s 34ms/step - loss: 0.0299 - accuracy: 0.9906 - val_loss: 0.1180 - val_accuracy: 0.9639
    Epoch 100/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0369 - accuracy: 0.9883
    Epoch 100: val_loss did not improve from 0.00553
    489/489 [==============================] - 17s 35ms/step - loss: 0.0369 - accuracy: 0.9883 - val_loss: 0.0349 - val_accuracy: 0.9862
    Epoch 101/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0253 - accuracy: 0.9917
    Epoch 101: val_loss improved from 0.00553 to 0.00515, saving model to datakeras\sqaut_model_checkpoint3.keras
    489/489 [==============================] - 18s 36ms/step - loss: 0.0253 - accuracy: 0.9917 - val_loss: 0.0052 - val_accuracy: 0.9992
    Epoch 102/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0409 - accuracy: 0.9873
    Epoch 102: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 34ms/step - loss: 0.0409 - accuracy: 0.9873 - val_loss: 0.0126 - val_accuracy: 0.9951
    Epoch 103/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0393 - accuracy: 0.9873
    Epoch 103: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 34ms/step - loss: 0.0394 - accuracy: 0.9872 - val_loss: 0.0102 - val_accuracy: 0.9969
    Epoch 104/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0218 - accuracy: 0.9935
    Epoch 104: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 34ms/step - loss: 0.0218 - accuracy: 0.9935 - val_loss: 0.0427 - val_accuracy: 0.9846
    Epoch 105/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0298 - accuracy: 0.9900
    Epoch 105: val_loss did not improve from 0.00515
    489/489 [==============================] - 18s 36ms/step - loss: 0.0298 - accuracy: 0.9900 - val_loss: 0.0392 - val_accuracy: 0.9857
    Epoch 106/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0303 - accuracy: 0.9904
    Epoch 106: val_loss did not improve from 0.00515
    489/489 [==============================] - 16s 34ms/step - loss: 0.0303 - accuracy: 0.9904 - val_loss: 0.0225 - val_accuracy: 0.9918
    Epoch 107/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0266 - accuracy: 0.9925
    Epoch 107: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 35ms/step - loss: 0.0266 - accuracy: 0.9925 - val_loss: 0.0190 - val_accuracy: 0.9939
    Epoch 108/10000
    487/489 [============================>.] - ETA: 0s - loss: 0.0464 - accuracy: 0.9863
    Epoch 108: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 35ms/step - loss: 0.0463 - accuracy: 0.9863 - val_loss: 0.0245 - val_accuracy: 0.9893
    Epoch 109/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0316 - accuracy: 0.9901
    Epoch 109: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 34ms/step - loss: 0.0315 - accuracy: 0.9901 - val_loss: 0.0114 - val_accuracy: 0.9977
    Epoch 110/10000
    487/489 [============================>.] - ETA: 0s - loss: 0.0197 - accuracy: 0.9938
    Epoch 110: val_loss did not improve from 0.00515
    489/489 [==============================] - 16s 34ms/step - loss: 0.0196 - accuracy: 0.9938 - val_loss: 0.0203 - val_accuracy: 0.9936
    Epoch 111/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0368 - accuracy: 0.9894
    Epoch 111: val_loss did not improve from 0.00515
    489/489 [==============================] - 16s 33ms/step - loss: 0.0367 - accuracy: 0.9894 - val_loss: 0.0228 - val_accuracy: 0.9918
    Epoch 112/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0345 - accuracy: 0.9885
    Epoch 112: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 34ms/step - loss: 0.0344 - accuracy: 0.9885 - val_loss: 0.0085 - val_accuracy: 0.9992
    Epoch 113/10000
    488/489 [============================>.] - ETA: 0s - loss: 0.0211 - accuracy: 0.9933
    Epoch 113: val_loss did not improve from 0.00515
    489/489 [==============================] - 16s 33ms/step - loss: 0.0211 - accuracy: 0.9933 - val_loss: 0.0110 - val_accuracy: 0.9954
    Epoch 114/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0302 - accuracy: 0.9914
    Epoch 114: val_loss did not improve from 0.00515
    489/489 [==============================] - 17s 34ms/step - loss: 0.0302 - accuracy: 0.9914 - val_loss: 0.0141 - val_accuracy: 0.9949
    Epoch 115/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0392 - accuracy: 0.9883
    Epoch 115: val_loss did not improve from 0.00515
    489/489 [==============================] - 16s 33ms/step - loss: 0.0392 - accuracy: 0.9883 - val_loss: 0.0225 - val_accuracy: 0.9905
    Epoch 116/10000
    489/489 [==============================] - ETA: 0s - loss: 0.0339 - accuracy: 0.9895Restoring model weights from the end of the best epoch: 101.
    
    Epoch 116: val_loss did not improve from 0.00515
    489/489 [==============================] - 15s 31ms/step - loss: 0.0339 - accuracy: 0.9895 - val_loss: 0.0073 - val_accuracy: 0.9982
    Epoch 116: early stopping
    


```python
 import matplotlib.pyplot as plt

plt.figure(figsize=(5,3))
plt.plot(hist.history['loss'], label='loss')
plt.plot(hist.history['accuracy'], label='accuracy')
plt.plot(hist.history['val_loss'], label='val_loss')
plt.plot(hist.history['val_accuracy'], label='val_accuracy')
plt.xlabel('Epochs')
plt.ylabel('Error')
plt.legend()
plt.show()
```

## 모델 평가


```python
from tensorflow.keras.models import load_model

# 저장된 모델을 불러오기
model = load_model('datakeras\\sqaut_model_checkpoint2.keras')

# 모델 요약 출력 (모델 구조 확인)
model.summary()
```

    Model: "sequential_7"
    _________________________________________________________________
     Layer (type)                Output Shape              Param #   
    =================================================================
     lstm_30 (LSTM)              (None, 30, 128)           78336     
                                                                     
     dropout_27 (Dropout)        (None, 30, 128)           0         
                                                                     
     lstm_31 (LSTM)              (None, 30, 64)            49408     
                                                                     
     dropout_28 (Dropout)        (None, 30, 64)            0         
                                                                     
     lstm_32 (LSTM)              (None, 30, 32)            12416     
                                                                     
     dropout_29 (Dropout)        (None, 30, 32)            0         
                                                                     
     lstm_33 (LSTM)              (None, 16)                3136      
                                                                     
     dropout_30 (Dropout)        (None, 16)                0         
                                                                     
     dense_7 (Dense)             (None, 4)                 68        
                                                                     
    =================================================================
    Total params: 143,364
    Trainable params: 143,364
    Non-trainable params: 0
    _________________________________________________________________
    


```python
# 모델 평가
loss, accuracy = model.evaluate(test_X, test_y)
print(f"Test Loss: {loss}")
print(f"Test Accuracy: {accuracy}")

```

    123/123 [==============================] - 2s 11ms/step - loss: 0.0030 - accuracy: 0.9992
    Test Loss: 0.002952232724055648
    Test Accuracy: 0.9992323517799377
    


```python
# 모델 예측
predictions = model.predict(test_X)

# 예측 결과 출력
print(predictions)

```

    123/123 [==============================] - 2s 11ms/step
    [[2.9814466e-05 4.1898675e-05 9.9987900e-01 4.9267725e-05]
     [4.7198435e-05 8.7185894e-05 9.9979728e-01 6.8329246e-05]
     [1.8201172e-05 4.4052467e-06 8.0586860e-06 9.9996924e-01]
     ...
     [9.9981672e-01 1.4466449e-04 5.8796672e-06 3.2747459e-05]
     [1.1760959e-04 9.9986506e-01 1.2602399e-05 4.6688642e-06]
     [6.7293375e-05 9.9992025e-01 9.5290770e-06 2.8455097e-06]]
    

## 학습된 모델을 파일에 저장


```python
# 학습된 모델을 파일에 저장
model.save('data\\lstm_walk_run_classify_model.keras')
print('모델을 파일에 저장함')
```

    모델을 파일에 저장함
    

## 저장된 모델을 파일에서 로드


```python
from tensorflow.keras.models import load_model

loaded_lstm_model = load_model('datakeras\\sqaut_model_checkpoint2.keras')   # 원본 비디오 학습모델
loaded_lstm_model
print('모델 로드함')
```

    모델 로드함
    

## 실제 비디오 파일 분류


```python
%%writefile fastApiServer.py
import os
import re
import cv2
import joblib
import shutil
import openai
import tempfile
import requests
import numpy as np
import pandas as pd
import mediapipe as mp 
import tensorflow as tf
from collections import deque
from dotenv import load_dotenv
from pydantic import BaseModel
from tensorflow.keras.models import load_model
from fastapi.responses import JSONResponse
from fastapi.staticfiles import StaticFiles
from fastapi.middleware.cors import CORSMiddleware
from fastapi.exceptions import RequestValidationError
from fastapi import FastAPI, HTTPException, File, UploadFile, Request
from langchain_openai import ChatOpenAI   # instruct 모델은 OpenAI
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import CharacterTextSplitter

app= FastAPI()
app

load_dotenv()

openai.api_key = os.getenv("OPENAI_API_KEY")
llm = ChatOpenAI(model="gpt-4o-mini")
llm

LOCAL_DIRECTORY = os.path.join(os.path.dirname(__file__), "fitizenmovie")
app.mount("/videos", StaticFiles(directory=LOCAL_DIRECTORY), name="videos")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # 모든 도메인에서의 요청을 허용하려면 "*" 사용
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 서버 상태 확인을 위한 기본 엔드포인트
@app.get("/")
def read_root():
    return {"message": "Welcome to test FastAPI!"}

class VideoRequest(BaseModel):
    video_url: str

loaded_lstm_model = load_model('datakeras\\sqaut_model_checkpoint2.keras')  # 모델 경로 설정

@app.post("/analyzevideo")
async def analyze_video(request: VideoRequest):
    try:
        # URL로부터 비디오 스트림 가져오기
        try:
            response = requests.get(request.video_url, stream=True,  verify=False)
            response.raise_for_status()
        except requests.exceptions.RequestException as e:
            print(f"Step 2 Error: {str(e)}")
            raise HTTPException(status_code=500, detail=f"비디오 URL 요청 오류: {str(e)}")
        
        # 임시 파일에 비디오 저장
        try:
            with tempfile.NamedTemporaryFile(delete=False, suffix=".mp4") as tmp_file:
                tmp_path = tmp_file.name
                for chunk in response.iter_content(chunk_size=1024):
                    if chunk:
                        tmp_file.write(chunk)
        except Exception as e:
            print(f"Step 3 Error: {str(e)}")
            raise HTTPException(status_code=500, detail=f"임시 파일 저장 중 오류 발생: {str(e)}")

        # 비디오 파일을 열어서 프레임별로 처리
        try:
            cap = cv2.VideoCapture(tmp_path)
            if not cap.isOpened():
                raise HTTPException(status_code=500, detail="비디오 파일을 열 수 없습니다.")
        except Exception as e:
            print(f"Step 4 Error: {str(e)}")
            raise HTTPException(status_code=500, detail=f"비디오 파일 열기 오류: {str(e)}")

        # 모델 로드 (경로 확인)
        try: 
            loaded_lstm_model
        except Exception as e:
            print(f"Step 5 Error: {str(e)}")
            raise HTTPException(status_code=500, detail=f"LSTM 모델 로드 오류: {str(e)}")
        
        try:
            mp_drawing = mp.solutions.drawing_utils
            mp_pose = mp.solutions.pose
            pose = mp_pose.Pose(min_detection_confidence=0.5, min_tracking_confidence=0.5)
        except Exception as e:
            print(f"Step 6 Error: {str(e)}")
            raise HTTPException(status_code=500, detail=f"mediapipe pose 초기화 오류: {str(e)}")

         # 분석된 비디오를 저장할 경로 설정
        w = round(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
        h = round(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
        fps = cap.get(cv2.CAP_PROP_FPS)
        # 'H264' 또는 'avc1' Ai서버로 올릴시 openh264-1.8.0-win64.dll 다운후 파이썬스크립트에 적용
        fourcc = cv2.VideoWriter_fourcc(*'H264')  
        output_video_path = 'fitizenmovie/processed_' + os.path.basename(tmp_path)
        out = cv2.VideoWriter(output_video_path, fourcc, fps, (w, h))

        frame_cnt = 0
        sequence_dq = deque(maxlen=30)
        analysis_results = []
        bone_idx = [11, 12, 13, 14, 15, 16, 23, 24, 25, 25, 27, 28]  # 관절 인덱스

        # 비디오 분석 루프
        try:
            while cap.isOpened():
                ret, frame = cap.read()
                if not ret:
                    break  
                frame_cnt += 1
                print(f"Step 7: Processing frame {frame_cnt}")  # 프레임 처리 중

                # 이미지 전처리 및 포즈 추출
                image = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
                image.flags.writeable = False
                results = pose.process(image)
                image.flags.writeable = True
                image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
                mp_drawing.draw_landmarks(image, results.pose_landmarks, mp_pose.POSE_CONNECTIONS)  # 랜드마크 정보를 사용하여 연결선을 그림
                out.write(image)

                if results.pose_landmarks is None:
                    print(f"No landmarks detected for frame {frame_cnt}")
                    analysis_results.append({"frame": frame_cnt, "prediction": "No landmarks"})
                    continue

                # 관절 위치 데이터 수집
                row = []
                for idx in bone_idx:
                    row.extend([round(results.pose_landmarks.landmark[idx].x, 5),
                                round(results.pose_landmarks.landmark[idx].y, 5)])
                sequence_dq.append(row)

                # 시퀀스 길이가 충분히 쌓였을 때 예측 수행
                if len(sequence_dq) == 30:
                    pred = loaded_lstm_model.predict(np.array(list(sequence_dq)).reshape(1, 30, 24))
                    pred_value = pred[0].argmax()
                    pose_code = str(pred_value)
                    analysis_results.append(f"{frame_cnt}:{pose_code}")
        except Exception as e:
            print(f"Step 7 Error: {str(e)}")
            raise HTTPException(status_code=500, detail=f"비디오 분석 오류: {str(e)}")

        cap.release()
        out.release()
        pose.close()

        # 임시 파일 삭제
        if os.path.exists(tmp_path):
            os.remove(tmp_path)
        
        ai_server_url = f"{os.path.basename(output_video_path)}"
        
        analysis_result_str = ",".join(analysis_results)
        aianswer = await analyze_video_ask_chatgpt(analysis_result_str)
        
        return {
            "analysis_results": analysis_result_str,
            "aivideourl": ai_server_url,
            "aianswer": aianswer.get("answer", "응답 없음")
        }

    except Exception as e:
        print(f"알 수 없는 오류 발생: {str(e)}")  # 전체적인 예외 처리
        raise HTTPException(status_code=500, detail=f"알 수 없는 오류 발생: {str(e)}")

async def analyze_video_ask_chatgpt(question_str: str):
    try:
        vector_store = get_or_create_vector_store()

        # 관련 문서 검색
        relevant_docs = search_relevant_docs(vector_store, question_str)


        # 관련 문서를 하나의 텍스트로 합치기
        relevant_texts = " ".join([doc.page_content for doc in relevant_docs])

        # GPT 프롬프트 생성
        gpt_prompt = (
            f"다음 스쿼트 자세 프레임 데이터를 분석하고 피드백을 제공하세요.\n\n"
            f"프레임 데이터: {question_str}\n\n"
            "자세 값:\n"
            "  0: 올바른 자세.\n"
            "  1: 무릎 문제 (예: 무릎이 안쪽으로 움직이거나, 발끝을 초과함).\n"
            "  2: 깊이 문제 (예: 너무 얕거나 너무 깊음).\n"
            "  3: 허리 각도 문제 (예: 둥글거나 과도하게 펴짐).\n\n"
            "규칙:\n"
            "- 반드시 한국어로만 작성하세요. 영어로 응답하지 마세요.\n"
            "- 제공된 프레임 데이터에 없는 자세 값에 대해서는 피드백을 작성하지 마세요.\n"
            "- 특정 자세 값이 많은 경우 해당 문제에 대한 피드백에 집중하세요.\n"
            "- 여러 자세 값이 섞여 있는 경우, 각 유형별로 제공된 프레임 데이터에 있는 자세 값에 대해 분석하고 피드백을 작성하세요.\n"
            "- 프레임 데이터 갯수를 정확하게 작성하세요.\n"
            "- 문제를 요약하고, 해결 방법을 제안하세요.\n\n"
            "분석 결과를 아래에 한국어로만 작성하세요:"
        )

        # GPT 모델 호출
        gpt_response = llm.invoke(gpt_prompt)

        # 응답에서 내용을 추출
        answer = gpt_response.content

        # 결과 반환
        return {"answer": answer}
    except Exception as e:
        print(f"Error in analyze_video_ask_chatgpt: {str(e)}")
        raise HTTPException(status_code=500, detail=str(e))

# 요청 바디 모델 정의
class QuestionRequest(BaseModel):
    question: str

VECTOR_STORE_FILE = "vector_store.faiss"
PDF_FILE = "<파일이름>.pdf"

# 벡터 스토어 생성 함수
def create_vector_store_from_pdf(pdf_file):
    try:
        loader = PyPDFLoader(pdf_file)
        documents = loader.load()
    except Exception as e:
        print(f"Error while loading PDF file: {e}")
        raise HTTPException(status_code=500, detail=f"PDF 파일을 로드할 수 없습니다: {e}")

    try:
        text_splitter = CharacterTextSplitter(chunk_size=500, chunk_overlap=0)
        docs = text_splitter.split_documents(documents)
    except Exception as e:
        print(f"Error while splitting documents: {e}")
        raise HTTPException(status_code=500, detail=f"문서 청크 처리 중 오류 발생: {e}")

    try:
        embeddings = OpenAIEmbeddings()
        vector_store = FAISS.from_documents(docs, embeddings)
        return vector_store
    except Exception as e:
        print(f"Error while creating vector store: {e}")
        raise HTTPException(status_code=500, detail=f"벡터 스토어 생성 중 오류 발생: {e}")


# 벡터 스토어 저장 함수
def save_vector_store(vector_store, file_path):
    vector_store.save_local(file_path)

# 벡터 스토어 로드 함수
def load_vector_store(file_path):
    embeddings = OpenAIEmbeddings()
    return FAISS.load_local(file_path, embeddings, allow_dangerous_deserialization=True)

# 사용자의 질문(query)과 유사한 문서를 검색
def search_relevant_docs(vector_store, query):
    embeddings = OpenAIEmbeddings()
    query_embedding = embeddings.embed_query(query)
    results = vector_store.similarity_search_by_vector(query_embedding, k=3)
    return results

# ChatGPT API 호출 함수 (검색된 문서에 기반한 답변 생성)
def call_chatgpt_api(prompt):
    response = openai.Completion.create(
        model="gpt-4o-mini",  # 사용할 GPT 모델
        prompt=prompt,
        max_tokens=100
    )
    return response.choices[0].text.strip()
def get_or_create_vector_store():
    if os.path.exists(VECTOR_STORE_FILE):
        return load_vector_store(VECTOR_STORE_FILE)
    else:
        vector_store = create_vector_store_from_pdf(PDF_FILE)
        save_vector_store(vector_store, VECTOR_STORE_FILE)
        return vector_store    

#ssl_certfile="server.crt"
# FastAPI 앱 실행을 위한 코드
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="127.0.0.1", port=8000)
```
