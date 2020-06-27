# Tratamiento de ensayos Glaze PCA
Ensayos Glaze P3.5
In [186]:
archivos = os.listdir('ensayosglazep3_5')

del archivos[-1]
del archivos[-2]
print(archivos[1:])
['ens P3-5 _4A.20200624133351.txt', 'ens P3-5 _4B.20200624130421.txt', 'ens P3-5 _4C.20200624120317.txt', 'ens P3-5 _5A.20200624132349.txt', 'ens P3-5 _5B.20200624125347.txt', 'ens P3-5 _5C.20200624115252.txt', 'ens P3-5 _6A.20200624131543.txt', 'ens P3-5 _6B.20200624123654.txt', 'ens P3-5 _6C.20200624113757.txt', 'ens P3-52_005.20200624112505.txt']
In [161]:
import seaborn as sns
In [187]:
ensayos={}
for archivo in archivos[1:]:
    file=open('ensayosglazep3_5//'+archivo,'r')
    lineas=file.readlines()
    file.close()
    inicial=int(lineas[0])
    
    texto=''
    
    for linea in range(inicial-1,len(lineas)):
        texto=texto+lineas[linea]+'\n'
    file=open('temporal.txt','w')
    file.write(texto)
    file.close()
    df=pd.read_csv('temporal.txt',sep='\t', decimal=',')
  
    initial_time_hours=float(df[df.columns[0]].loc[0][-14:-12])
    initial_time_minutes=float(df[df.columns[0]].loc[0][-11:-9])
    initial_time_seconds = float(df[df.columns[0]].loc[0][-8:])
    initial_time=3600*initial_time_hours+60*initial_time_minutes+initial_time_seconds
    Time=[]
    for t in df[df.columns[0]]:
        initial_time_hours=float(t[-14:-12])
        initial_time_minutes=float(t[-11:-9])
        initial_time_seconds = float(t[-8:])
        Time.append(3600*initial_time_hours+60*initial_time_minutes+initial_time_seconds-initial_time)
    df.index=Time
    df['Tiempo']=Time
    df = df[df.Tiempo<120]
    ensayos.update({archivo[:-19]:df})
    print(archivo[:-19])
    df['A8'].plot(label=archivo[12:-19],linewidth=0.1)
plt.legend()
plt.title('Sensor de la punta')
plt.xlabel('t(s)')
plt.ylabel('T(ºC)')
plt.savefig('ensayos_glaze_35.pdf')
ens P3-5 _4A
ens P3-5 _4B
ens P3-5 _4C
ens P3-5 _5A
ens P3-5 _5B
ens P3-5 _5C
ens P3-5 _6A
ens P3-5 _6B
ens P3-5 _6C
ens P3-52_005

Se define la función de regresión como:

$$f(t)=a \frac{1 + m \exp(-(t-t_0)/\tau)}{ 1 + n \exp(-(t-t_0)/\tau)}$$
In [9]:
def exponential(t,t0,a,m,tao):
    import numpy as np
    n=6
    return a*(1+m*np.exp(-(t-t0)/tao))/(1+n*np.exp(-(t-t0)/tao))
La derivada temporal de la función:$$\frac{df}{dt}$$

In [10]:
def dexponential(a,m,tao,n,tiempo,t0):
    t=tiempo-t0
    import numpy as np
    A=a/(1+n*np.exp(-t/tao))**2;
    B=(1+n*np.exp(-t/tao))*(-m/tao*np.exp(-t/tao))
    C=-(1+m*np.exp(-t/tao))*(-n/tao*np.exp(-t/tao))
    df=A*(B+C)
    return df
In [168]:
def caracterizar_ensayo(archivo):
    if archivo[-2]=='4':
        MVD=20
    if archivo[-2]=='5':
        MVD=40
    if archivo[-2]=='6':
        MVD=70
    if archivo[-1]=='A':
        LWC=.3
    if archivo[-1]=='B':
        LWC=.6
    if archivo[-1]=='C':
        LWC=.9
    if archivo[-1]=='5':
        MVD = 20
        LWC =0.05
    return (LWC,MVD)
In [188]:
print(archivos[-3:])
sensores = ['A1', 'A2', 'A3', 'A4', 'A5', 'A6', 'A7', 'A8','Tiempo']
for archivo in ensayos:
    df = ensayos[archivo]
    plt.figure()
    df[sensores].plot(x='Tiempo')
['ens P3-5 _6B.20200624123654.txt', 'ens P3-5 _6C.20200624113757.txt', 'ens P3-52_005.20200624112505.txt']
<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

In [28]:
S_pta=[]
Time=[]
MVD=[]
LWC=[]
#del ensayos['P2,3 en IWT-70ms-sin spray']
for archivo in ensayos:
    print(archivo)
    df=ensayos[archivo]
    lwc,mvd= caracterizar_ensayo(archivo)
    print(lwc)
    for i in df.index:
        S_pta.append(df['A8'].loc[i])
        Time.append(i)
        MVD.append(mvd)
        LWC.append(lwc)
ens P3-5 _-13-4A
0.3
ens P3-5 _-13-4B
0.6
ens P3-5 _-13-4C
0.9
ens P3-5 _-13-5A
0.3
ens P3-5 _-13-5B
0.6
ens P3-5 _-13-5C
0.9
ens P3-5 _-13-6A
0.3
ens P3-5 _-13-6B
0.6
ens P3-5 _-13-6C
0.9
In [29]:
dframe=pd.DataFrame()
dframe['LWC']=LWC
dframe['MVD']=MVD
dframe['S_pta']= S_pta
dframe['Tiempo']=Time
In [30]:
tabla=[]
fila=0
columna = 0
fig, ax = plt.subplots(3,3,figsize=(20,20),sharey=True)
fig.suptitle('S_ext_7')
for gota in [20,40,70]:
    
    for contenido in [0.3,0.6,0.9]:
        
        Testeo=dframe[(dframe.MVD==gota)&(dframe.LWC==contenido)&(dframe.Tiempo<60)]
        if len(Testeo)==0:continue
        tiempo=list(Testeo.Tiempo)
        tempe=list((Testeo.S_pta))
        
        disparo_a=float(np.mean(tempe[-20:]))
        popt, pcov = curve_fit(exponential, tiempo, tempe,p0=(tiempo[0],disparo_a,-90,6),maxfev = 100000) 
        senal_aprox_rapido=[]
        t01=popt[0]
        a1=popt[1]
        m1=popt[2]
        #            n1=popt[3]
        tao1=popt[3]
        f=[]
        for t in tiempo:f.append(exponential(t,t01,a1,m1,tao1))
        
        
        df=[]
        for t in tiempo:df.append(dexponential(a1,m1,tao1,6,t,t01))
        maxdf=max(df)
        for d in range(len(df)):
            if df[d]==maxdf:
                t_max=tiempo[d]
                max_f=f[d]
        
        
        ax[fila,columna].plot([tiempo[0],tiempo[-1]],[f[0],f[0]],'k')
        
        ax[fila,columna].plot(tiempo,tempe,tiempo,f)
        ax[fila,columna].plot(t_max,max_f,'ok')
        ax[fila,columna].plot([tiempo[-1],tiempo[-1]],[f[0],f[0]+a1*(1-m1/6)],'k')
        #plt.arrow(tiempo[-1],f[0],0,a1*(1-m1/6)-0.4,head_width=2, head_length=0.4)
        ax[fila,columna].text(tiempo[-1]-3,(f[0]+f[0]+a1*(1-m1/6))/2,r'$\Delta T =$' +str(round(a1*(1-m1/6),2))+'ºC')
        #ax[fila,columna].axis([40,90,min(tempe)-.3,max(tempe)+.3])
        ax[fila,columna].text(t_max+.5,max_f,'$df/dt_{max} =$' +str(round(maxdf,2))+'ºC/s')
        if fila==2:ax[fila,columna].set_xlabel('t(s)')
        ax[fila,columna].set_ylabel('T(ºC)')
        ax[fila,columna].set_title('MVD='+str(gota)+'$\mu m$  LWC='+ str(contenido)+'$g/m^{3}$')
        tabla.append([gota,contenido,round(f[0],2),round(a1*(1-m1/6),2),round(maxdf,2)] )
        fila+=1
    fila=0
    columna+=1
plt.savefig('ensayos_rime2.pdf')

In [169]:
tabla=[]
for sensor in ['A1', 'A2', 'A3', 'A4', 'A5', 'A6', 'A7', 'A8']:
    print(sensor)
    S_pta=[]
    Time=[]
    MVD=[]
    LWC=[]
    for archivo in ensayos:
        df=ensayos[archivo]
        lwc,mvd= caracterizar_ensayo(archivo)
        for i in df.index:
            S_pta.append(df[sensor].loc[i])
            Time.append(i)
            MVD.append(mvd)
            LWC.append(lwc)
    dframe=pd.DataFrame()
    dframe['LWC']=LWC
    dframe['MVD']=MVD
    dframe['S_pta']= S_pta
    dframe['Tiempo']=Time

    fila=0
    columna = 0
    fig, ax = plt.subplots(3,3, sharey=False,figsize=(20,20))
    fig.suptitle(sensor)
    for gota in [20,40,70]:
        
        for contenido in [0.3,0.6,0.9]:
            
            Testeo=dframe[(dframe.MVD==gota)&(dframe.LWC==contenido)&(dframe.Tiempo<80)]
            if len(Testeo)==0:continue
            tiempo=list(Testeo.Tiempo)
            tempe=list((Testeo.S_pta))

            disparo_a=float(np.mean(tempe[-20:]))
            popt, pcov = curve_fit(exponential, tiempo, tempe,p0=(tiempo[0],disparo_a,-50,6),maxfev = 100000) 
            senal_aprox_rapido=[]
            t01=popt[0]
            a1=popt[1]
            m1=popt[2]
            #            n1=popt[3]
            tao1=popt[3]
            f=[]
            for t in tiempo:f.append(exponential(t,t01,a1,m1,tao1))


            df=[]
            for t in tiempo:df.append(dexponential(a1,m1,tao1,6,t,t01))
            maxdf=max(df)
            for d in range(len(df)):
                if df[d]==maxdf:
                    t_max=tiempo[d]
                    max_f=f[d]


            ax[fila,columna].plot([tiempo[0],tiempo[-1]],[f[0],f[0]],'k')

            ax[fila,columna].plot(tiempo,tempe,tiempo,f)
            ax[fila,columna].plot(t_max,max_f,'ok')
            ax[fila,columna].plot([tiempo[-1],tiempo[-1]],[f[0],f[0]+a1*(1-m1/6)],'k')
            #plt.arrow(tiempo[-1],f[0],0,a1*(1-m1/6)-0.4,head_width=2, head_length=0.4)
            ax[fila,columna].text(tiempo[-1]-3,(f[0]+f[0]+a1*(1-m1/6))/2,r'$\Delta T =$' +str(round(a1*(1-m1/6),2))+'ºC')
            #ax[fila,columna].axis([40,90,min(tempe)-.3,max(tempe)+.3])
            ax[fila,columna].text(t_max+.5,max_f,'$df/dt_{max} =$' +str(round(maxdf,2))+'ºC/s')
            if fila==2:ax[fila,columna].set_xlabel('t(s)')
            ax[fila,columna].set_ylabel('T(ºC)')
            ax[fila,columna].set_title('MVD='+str(gota)+'$\mu m$  LWC='+ str(contenido)+'$g/m^{3}$')
            tabla.append([sensor,gota,contenido,round(f[0],2),round(a1*(1-m1/6),2),round(maxdf,2)] )
            fila+=1
        fila=0
        columna+=1
    plt.savefig('Resultados_sensor_mayo//glaze//'+sensor+'.pdf')
A1
A2
A3
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in exp
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in multiply
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: invalid value encountered in true_divide
  after removing the cwd from sys.path.
A4
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in exp
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in multiply
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: invalid value encountered in true_divide
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in double_scalars
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:5: RuntimeWarning: overflow encountered in double_scalars
  """
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:6: RuntimeWarning: overflow encountered in double_scalars
  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: RuntimeWarning: invalid value encountered in double_scalars
  import sys
A5
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\scipy\optimize\minpack.py:808: OptimizeWarning: Covariance of the parameters could not be estimated
  category=OptimizeWarning)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in exp
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in multiply
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: invalid value encountered in true_divide
  after removing the cwd from sys.path.
A6
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in exp
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: invalid value encountered in true_divide
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in multiply
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in double_scalars
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:5: RuntimeWarning: overflow encountered in double_scalars
  """
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:6: RuntimeWarning: overflow encountered in double_scalars
  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: RuntimeWarning: invalid value encountered in double_scalars
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\scipy\optimize\minpack.py:808: OptimizeWarning: Covariance of the parameters could not be estimated
  category=OptimizeWarning)
A7
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in exp
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in multiply
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: invalid value encountered in true_divide
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\scipy\optimize\minpack.py:808: OptimizeWarning: Covariance of the parameters could not be estimated
  category=OptimizeWarning)
A8
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in exp
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in multiply
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: invalid value encountered in true_divide
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:5: RuntimeWarning: overflow encountered in double_scalars
  """
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:6: RuntimeWarning: overflow encountered in double_scalars
  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: RuntimeWarning: invalid value encountered in double_scalars
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:4: RuntimeWarning: overflow encountered in double_scalars
  after removing the cwd from sys.path.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\scipy\optimize\minpack.py:808: OptimizeWarning: Covariance of the parameters could not be estimated
  category=OptimizeWarning)








In [12]:
BD_glaze=pd.DataFrame(data=tabla,columns=['sensor','MVD','LWC','T_0','Delta_T','dT'])
BD_glaze.to_csv('Resultados_sensor_mayo//glaze//basededatos.csv')
In [24]:
from pptx import Presentation
from pptx.util import Inches

def nueva_diapo(nombre_imagen):  
    global prs
    title_slide_layout = prs.slide_layouts[0]
    img_path = nombre_imagen
    blank_slide_layout = prs.slide_layouts[6]
    slide = prs.slides.add_slide(blank_slide_layout)
    title = slide.shapes.title
    title.text = titulo
    left = top = Inches(1)
    pic = slide.shapes.add_picture(img_path, left, top)
    left = Inches(5)
    height = Inches(5.5)
    pic = slide.shapes.add_picture(img_path, left, top, height=height)
In [36]:
prs = Presentation()
tabla=[]
for sensor in ['A1', 'A2', 'A3', 'A4', 'A5', 'A6', 'A7', 'A8']:
    print(sensor)
    S_pta=[]
    Time=[]
    MVD=[]
    LWC=[]
    for archivo in ensayos:
        df=ensayos[archivo]
        lwc,mvd= caracterizar_ensayo(archivo)
        for i in df.index:
            S_pta.append(df[sensor].loc[i])
            Time.append(i)
            MVD.append(mvd)
            LWC.append(lwc)
    dframe=pd.DataFrame()
    dframe['LWC']=LWC
    dframe['MVD']=MVD
    dframe[sensor]= S_pta
    dframe['Tiempo']=Time
    for gota in [20,40,70]:
        
        for contenido in [0.3,0.6,0.9]:
            
            Testeo=dframe[(dframe.MVD==gota)&(dframe.LWC==contenido)&(dframe.Tiempo<100)]
            if len(Testeo)==0:continue
            Testeo.plot(x='Tiempo',y=sensor)
            
            titulo = 'LWC='+str(contenido)+'g/m3 MVD='+str(gota)+'\n'+sensor
            nombre_imagen ='Resultados_sensor_mayo//glaze//'+sensor+str(gota)+str(contenido)+'.png'
            plt.savefig(nombre_imagen)
            img_path = nombre_imagen
            blank_slide_layout = prs.slide_layouts[6]
            slide = prs.slides.add_slide(blank_slide_layout)
            left = top = width = height = Inches(1)
            txBox = slide.shapes.add_textbox(left, Inches(0), width, height)
            tf = txBox.text_frame
            p = tf.add_paragraph()
            p.text =titulo
            p.font.bold = True
            left = top = Inches(1)
        
            left = Inches(2)
            height = Inches(5.5)
            pic = slide.shapes.add_picture(img_path, left, top, height=height)
prs.save('test.pptx')
A1
A2
A3
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
A4
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
A5
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
A6
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
A7
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
A8
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\pandas\plotting\_matplotlib\core.py:320: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
  fig = self.plt.figure(figsize=self.figsize)








































































In [ ]:

In [43]:
prs = Presentation()

sensores = ['A1', 'A2', 'A3', 'A4', 'A5', 'A6', 'A7', 'A8','Tiempo']
for archivo in ensayos:
    df=ensayos[archivo]
    contenido,gota= caracterizar_ensayo(archivo)
    df[sensores].plot(x='Tiempo')
    plt.grid()
    titulo = 'LWC='+str(contenido)+'g/m3 MVD='+str(gota)+'\n'+sensor
    nombre_imagen ='Resultados_sensor_mayo//glaze//'+sensor+str(gota)+str(contenido)+'.jpg'
    plt.savefig(nombre_imagen)
    img_path = nombre_imagen
    blank_slide_layout = prs.slide_layouts[6]
    slide = prs.slides.add_slide(blank_slide_layout)
    left = top = width = height = Inches(1)
    txBox = slide.shapes.add_textbox(left, Inches(0), width, height)
    tf = txBox.text_frame
    p = tf.add_paragraph()
    p.text =titulo
    p.font.bold = True
    left = top = Inches(1)

    left = Inches(2)
    height = Inches(5.5)
    pic = slide.shapes.add_picture(img_path, left, top, height=height)
    
prs.save('Ensayos.pptx')









In [82]:
from sklearn.decomposition import PCA
from sklearn.preprocessing import scale
In [189]:
for ensayo in ensayos: 
    plt.figure()
    df = ensayos[ensayo][sensores]
    Delta = []
    for i in range(2,9):
        Delta.append('Delta_'+str(i))
        df['Delta_'+str(i)]=df['A'+str(i)]-df['A1']
    pca = PCA(n_components=2, svd_solver='full')
    X = np.array(df[Delta])
    X = scale(X)
    t = np.array(df['Tiempo'])
    X_transform = pca.fit_transform(X)
    media = (np.mean(X_transform[:10,0]),np.mean(X_transform[:10,1]))
    for i in [0,1]:X_transform[:,i]=X_transform[:,i]-media[i]
    df = pd.DataFrame(data=X_transform,columns=['C1','C2'])
    df['Time']=t
    sns.scatterplot(x="C1", y="C2", hue="Time", data=df)
    plt.title(ensayo[-2:])
    pca.fit(X)
    #print(pca.explained_variance_ratio_)
    print(ensayo)
    print(pca.components_)
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
ens P3-5 _4A
[[ 0.27041117 -0.0434145  -0.22730928 -0.41413602 -0.49314354 -0.47872891
  -0.47900199]
 [-0.49018667 -0.59341824 -0.51927007 -0.31265065  0.01058448  0.13750785
   0.14546318]]
ens P3-5 _4B
[[ 0.29594547  0.10923306 -0.36720669 -0.42521849 -0.44086744 -0.4405408
  -0.44316205]
 [-0.53093885 -0.7220554  -0.39548041 -0.18982171 -0.05986524  0.02268456
   0.0142987 ]]
ens P3-5 _4C
[[ 0.26751761  0.08473833 -0.33465218 -0.43829006 -0.45475268 -0.45095261
  -0.45497827]
 [-0.54315338 -0.68344506 -0.45719011 -0.16214866 -0.01821135  0.04134122
   0.02305484]]
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
ens P3-5 _5A
[[ 0.28148184  0.14171058 -0.20059279 -0.42895101 -0.47600591 -0.47250961
  -0.47602805]
 [-0.5053626  -0.60422598 -0.56519247 -0.24048195 -0.03985764  0.02431187
  -0.00811342]]
ens P3-5 _5B
[[ 0.10429444 -0.28669948 -0.40273648 -0.43989003 -0.43213683 -0.42365356
  -0.43011811]
 [ 0.73926045  0.55273789  0.27641584  0.00345931 -0.11478511 -0.19069102
  -0.14838613]]
ens P3-5 _5C
[[-0.04895773 -0.30658933 -0.42783439 -0.42304688 -0.42394604 -0.42082524
  -0.42985006]
 [-0.81090443 -0.49107748 -0.11418742  0.06810659  0.17958077  0.18465952
   0.13134404]]
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
ens P3-5 _6A
[[-0.32927034 -0.2179271   0.16160963  0.38643203  0.46588997  0.47543285
   0.4749227 ]
 [-0.45050406 -0.56464219 -0.58342057 -0.34961157 -0.12268951  0.02124415
   0.01065159]]
ens P3-5 _6B
[[ 0.08973071  0.31296102  0.40027394  0.44723526  0.43763764  0.41396436
   0.41336666]
 [-0.70115212 -0.49860167 -0.26184393  0.05562567  0.12972311  0.29517791
   0.29011641]]
ens P3-5 _6C
[[ 0.12620537 -0.36227787 -0.40188229 -0.41620368 -0.41920873 -0.41083791
  -0.41661533]
 [-0.88755138 -0.34813657 -0.24087917 -0.03244301  0.06739258  0.13007165
   0.10255616]]
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:7: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  import sys
ens P3-52_005
[[ 0.34231849  0.375675    0.38844249  0.39969281  0.40218037  0.35694291
   0.3766791 ]
 [-0.46160613 -0.39820909 -0.24607072 -0.09178284  0.16449074  0.58019566
   0.44236886]]










In [194]:
DF =list()
for ensayo in ensayos: 
    
    df = ensayos[ensayo][sensores]
    Delta = []
    for i in range(2,9):
        Delta.append('Delta_'+str(i))
        df['Delta_'+str(i)]=df['A'+str(i)]-df['A1']
    contenido,gota= caracterizar_ensayo(ensayo)
    LWC=[contenido for _ in range(len(df.index))]
    MVD=[gota for _ in range(len(df.index))]
    df['LWC']=LWC
    df['MVD']=MVD
    df['condicion']=ensayo[-2:]
    DF.append(df)
DF = pd.concat(DF)
print(DF.head())
pca = PCA(n_components=3, svd_solver='full')
X = np.array(DF[Delta])
X = scale(X)
X_transform = pca.fit_transform(X)
df = pd.DataFrame(data=X_transform,columns=['C1','C2','C3'])
df['LWC']=np.array(DF['LWC'])
df['MVD']=np.array(DF['MVD'])
df['Time']=np.array(DF['Tiempo'])
df['T_ref']=np.array(DF['A1'])
df['condicion']=np.array(DF['condicion'])
df.index=df['Time']
for lwc in [0.05,0.3,0.6,0.9]:
    for mvd in [20,40,70]:
        plt.figure()
        titulo ='LWC='+str(lwc)+'g/m3   MVD='+str(mvd)+'u'
        sns.scatterplot(x="C1", y="C2", hue="Time", data=df[(df.MVD == mvd)&(df.LWC==lwc)])
        plt.title(titulo)
        print(titulo)
        print(np.mean(df['C1'][(df.MVD == mvd)&(df.LWC==lwc)].loc[70:80]),np.mean(df['C2'][(df.MVD == mvd)&(df.LWC==lwc)].loc[70:80]))
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:8: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:12: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  if sys.path[0] == '':
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:13: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  del sys.path[0]
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:14: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  
        A1     A2     A3     A4     A5     A6     A7     A8  Tiempo  Delta_2  \
0.0 -4.465 -4.316 -4.434 -4.520 -4.615 -4.521 -4.715 -4.736     0.0    0.149   
0.2 -4.245 -4.407 -4.429 -4.434 -4.569 -4.517 -4.725 -4.753     0.2   -0.162   
0.4 -4.392 -4.552 -4.369 -4.360 -4.520 -4.511 -4.593 -4.697     0.4   -0.160   
0.6 -4.512 -4.361 -4.386 -4.629 -4.490 -4.564 -4.573 -4.669     0.6    0.151   
0.8 -4.287 -4.407 -4.427 -4.489 -4.479 -4.655 -4.663 -4.657     0.8   -0.120   

     Delta_3  Delta_4  Delta_5  Delta_6  Delta_7  Delta_8  LWC  MVD condicion  
0.0    0.031   -0.055   -0.150   -0.056   -0.250   -0.271  0.3   20        4A  
0.2   -0.184   -0.189   -0.324   -0.272   -0.480   -0.508  0.3   20        4A  
0.4    0.023    0.032   -0.128   -0.119   -0.201   -0.305  0.3   20        4A  
0.6    0.126   -0.117    0.022   -0.052   -0.061   -0.157  0.3   20        4A  
0.8   -0.140   -0.202   -0.192   -0.368   -0.376   -0.370  0.3   20        4A  
LWC=0.05g/m3   MVD=20u
-3.0311650033083732 0.20516883511955336
LWC=0.05g/m3   MVD=40u
nan nan
LWC=0.05g/m3   MVD=70u
nan nan
LWC=0.3g/m3   MVD=20u
0.2668500107993788 -0.3882036834915731
LWC=0.3g/m3   MVD=40u
-0.27072153724172493 -0.20745900858018773
LWC=0.3g/m3   MVD=70u
0.20207849878909642 -0.27314133652380673
LWC=0.6g/m3   MVD=20u
2.7445736153836453 -0.41801774381872214
LWC=0.6g/m3   MVD=40u
3.1137642860491312 0.22534296849109847
LWC=0.6g/m3   MVD=70u
2.678296094117362 0.1465075365013658
LWC=0.9g/m3   MVD=20u
2.7084911640819067 -0.3483881668921856
LWC=0.9g/m3   MVD=40u
4.918343468762319 0.7724199160182386
LWC=0.9g/m3   MVD=70u
3.99859361073194 0.5948149331974404












In [195]:
serie = ['LWC='+str(i) for i in list(df['LWC'])]
df['LWC_string']=serie
sns.scatterplot(x="C1", y="C2", hue="LWC_string", data=df[(df.Time<80)&(df.Time>70)])
plt.grid()
plt.figure()
sns.scatterplot(x="C1", y="C3", hue="LWC_string", data=df[(df.Time<80)&(df.Time>70)])
plt.grid()
plt.figure()
sns.scatterplot(x="C2", y="C3", hue="LWC_string", data=df[(df.Time<80)&(df.Time>70)])
plt.grid()



In [197]:
for LWC_elegido in [0.3,0.6,0.9]:
    DF =list()
    for ensayo in ensayos: 

        df = ensayos[ensayo][sensores]

        Delta = []
        for i in range(2,9):
            Delta.append('Delta_'+str(i))
            df['Delta_'+str(i)]=df['A'+str(i)]-df['A1']
        contenido,gota= caracterizar_ensayo(ensayo)
        LWC=[contenido for _ in range(len(df.index))]
        MVD=[gota for _ in range(len(df.index))]
        df['LWC']=LWC

        df['MVD']=MVD
        df['condicion']=ensayo[-2:]
        df = df[df.LWC==LWC_elegido]
        DF.append(df)
    DF = pd.concat(DF)
    print(DF.head())
    pca = PCA(n_components=3, svd_solver='full')
    X = np.array(DF[Delta])
    X = scale(X)
    X_transform = pca.fit_transform(X)
    df = pd.DataFrame(data=X_transform,columns=['C1','C2','C3'])
    df['LWC']=np.array(DF['LWC'])
    df['MVD']=np.array(DF['MVD'])
    df['Time']=np.array(DF['Tiempo'])
    df['T_ref']=np.array(DF['A1'])
    df['condicion']=np.array(DF['condicion'])
    df.index=df['Time']

    serie = ['MVD='+str(i)+'u' for i in list(df['MVD'])]
    df['MVD_string']=serie
    
    plt.figure()
    f, axes = plt.subplots(1, 3, figsize=(16, 4), sharex=False)
    f.suptitle(LWC_elegido)
    sns.scatterplot(x="C1", y="C2", hue="MVD_string", data=df[(df.Time<80)&(df.Time>60)],ax=axes[0])
    sns.scatterplot(x="C1", y="C3", hue="MVD_string", data=df[(df.Time<80)&(df.Time>60)],ax=axes[1])
    sns.scatterplot(x="C2", y="C3", hue="MVD_string", data=df[(df.Time<80)&(df.Time>60)],ax=axes[2])
    for i in range(3):axes[i].grid()
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:10: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  # Remove the CWD from sys.path while we load stuff.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:14: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:16: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  app.launch_new_instance()
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:17: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
        A1     A2     A3     A4     A5     A6     A7     A8  Tiempo  Delta_2  \
0.0 -4.465 -4.316 -4.434 -4.520 -4.615 -4.521 -4.715 -4.736     0.0    0.149   
0.2 -4.245 -4.407 -4.429 -4.434 -4.569 -4.517 -4.725 -4.753     0.2   -0.162   
0.4 -4.392 -4.552 -4.369 -4.360 -4.520 -4.511 -4.593 -4.697     0.4   -0.160   
0.6 -4.512 -4.361 -4.386 -4.629 -4.490 -4.564 -4.573 -4.669     0.6    0.151   
0.8 -4.287 -4.407 -4.427 -4.489 -4.479 -4.655 -4.663 -4.657     0.8   -0.120   

     Delta_3  Delta_4  Delta_5  Delta_6  Delta_7  Delta_8  LWC  MVD condicion  
0.0    0.031   -0.055   -0.150   -0.056   -0.250   -0.271  0.3   20        4A  
0.2   -0.184   -0.189   -0.324   -0.272   -0.480   -0.508  0.3   20        4A  
0.4    0.023    0.032   -0.128   -0.119   -0.201   -0.305  0.3   20        4A  
0.6    0.126   -0.117    0.022   -0.052   -0.061   -0.157  0.3   20        4A  
0.8   -0.140   -0.202   -0.192   -0.368   -0.376   -0.370  0.3   20        4A  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:10: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  # Remove the CWD from sys.path while we load stuff.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:14: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:16: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  app.launch_new_instance()
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:17: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
        A1     A2     A3     A4     A5     A6     A7     A8  Tiempo  Delta_2  \
0.0 -4.650 -4.724 -4.837 -4.930 -4.712 -4.776 -4.853 -4.873     0.0   -0.074   
0.2 -4.815 -4.750 -4.733 -4.844 -4.934 -4.797 -4.762 -4.741     0.2    0.065   
0.4 -5.001 -4.758 -4.689 -4.924 -4.874 -4.827 -4.613 -4.801     0.4    0.243   
0.6 -4.877 -4.760 -4.715 -4.724 -4.689 -4.828 -4.722 -4.898     0.6    0.117   
0.8 -4.931 -4.720 -4.852 -4.845 -4.789 -4.803 -4.810 -4.822     0.8    0.211   

     Delta_3  Delta_4  Delta_5  Delta_6  Delta_7  Delta_8  LWC  MVD condicion  
0.0   -0.187   -0.280   -0.062   -0.126   -0.203   -0.223  0.6   20        4B  
0.2    0.082   -0.029   -0.119    0.018    0.053    0.074  0.6   20        4B  
0.4    0.312    0.077    0.127    0.174    0.388    0.200  0.6   20        4B  
0.6    0.162    0.153    0.188    0.049    0.155   -0.021  0.6   20        4B  
0.8    0.079    0.086    0.142    0.128    0.121    0.109  0.6   20        4B  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:10: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  # Remove the CWD from sys.path while we load stuff.
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:14: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:16: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  app.launch_new_instance()
C:\Users\Miguel\AppData\Local\Programs\Python\Python37\lib\site-packages\ipykernel_launcher.py:17: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
        A1     A2     A3     A4     A5     A6     A7     A8  Tiempo  Delta_2  \
0.0 -4.691 -4.735 -4.472 -4.658 -4.685 -4.692 -4.695 -4.587     0.0   -0.044   
0.2 -4.738 -4.525 -4.623 -4.543 -4.643 -4.712 -4.604 -4.713     0.2    0.213   
0.4 -4.830 -4.692 -4.635 -4.566 -4.617 -4.690 -4.672 -4.483     0.4    0.138   
0.6 -4.595 -4.642 -4.531 -4.567 -4.605 -4.575 -4.785 -4.638     0.6   -0.047   
0.8 -4.486 -4.691 -4.643 -4.683 -4.629 -4.642 -4.725 -4.586     0.8   -0.205   

     Delta_3  Delta_4  Delta_5  Delta_6  Delta_7  Delta_8  LWC  MVD condicion  
0.0    0.219    0.033    0.006   -0.001   -0.004    0.104  0.9   20        4C  
0.2    0.115    0.195    0.095    0.026    0.134    0.025  0.9   20        4C  
0.4    0.195    0.264    0.213    0.140    0.158    0.347  0.9   20        4C  
0.6    0.064    0.028   -0.010    0.020   -0.190   -0.043  0.9   20        4C  
0.8   -0.157   -0.197   -0.143   -0.156   -0.239   -0.100  0.9   20        4C  
<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

<Figure size 432x288 with 0 Axes>

In [151]:




