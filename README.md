name: Damas Taksi APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: {distribution: temurin, java-version: '17'}
      - uses: gradle/actions/setup-gradle@v4
        with: {gradle-version: '8.7'}
      - name: Loyihani yaratish
        run: |
          mkdir -p app/src/main/java/uz/jarvis/taksi app/src/main/assets app/src/main/res/drawable
          curl -fsSL https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js -o app/src/main/assets/three.min.js

          for f in shaders/CopyShader shaders/LuminosityHighPassShader postprocessing/EffectComposer postprocessing/RenderPass postprocessing/ShaderPass postprocessing/UnrealBloomPass; do
            curl -fsSL https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/$f.js -o app/src/main/assets/${f##*/}.js
          done

          cat > settings.gradle << 'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF

          cat > app/build.gradle << 'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
            namespace 'uz.jarvis.taksi'
            compileSdk 34
            defaultConfig { applicationId 'uz.jarvis.taksi'; minSdk 24; targetSdk 34; versionCode 1; versionName '1.0' }
          }
          EOF

          cat > app/src/main/res/drawable/icon.xml << 'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="108dp" android:height="108dp" android:viewportWidth="108" android:viewportHeight="108">
            <path android:fillColor="#14305C" android:pathData="M0,0h108v108h-108z"/>
            <path android:fillColor="#FFB300" android:pathData="M0,78h108v6h-108z"/>
            <path android:fillColor="#E01B24" android:pathData="M10,70L12,56L28,52L42,36L68,36L82,52L96,56L98,70Z"/>
            <path android:fillColor="#BFE3FF" android:pathData="M35,51L45,40L54,40L54,51ZM58,40L66,40L76,51L58,51Z"/>
            <path android:fillColor="#111111" android:pathData="M18,72a11,11 0,1 0,22 0a11,11 0,1 0,-22 0M68,72a11,11 0,1 0,22 0a11,11 0,1 0,-22 0"/>
            <path android:fillColor="#DDDDDD" android:pathData="M24,72a5,5 0,1 0,10 0a5,5 0,1 0,-10 0M74,72a5,5 0,1 0,10 0a5,5 0,1 0,-10 0"/>
          </vector>
          EOF

          cat > app/src/main/AndroidManifest.xml << 'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <application android:label="Damas Taksi" android:icon="@drawable/icon" android:hardwareAccelerated="true">
              <activity android:name=".MainActivity" android:exported="true"
                android:screenOrientation="sensorLandscape"
                android:configChanges="orientation|screenSize|keyboardHidden"
                android:theme="@android:style/Theme.NoTitleBar.Fullscreen">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF

          cat > app/src/main/java/uz/jarvis/taksi/MainActivity.java << 'EOF'
          package uz.jarvis.taksi;
          import android.app.Activity;
          import android.os.Bundle;
          import android.view.View;
          import android.webkit.WebView;
          public class MainActivity extends Activity {
            WebView w;
            protected void onCreate(Bundle b) {
              super.onCreate(b);
              if (android.os.Build.VERSION.SDK_INT >= 28) getWindow().getAttributes().layoutInDisplayCutoutMode = 1;
              w = new WebView(this);
              w.getSettings().setJavaScriptEnabled(true);
              w.getSettings().setDomStorageEnabled(true);
              w.getSettings().setAllowFileAccess(true);
              w.getSettings().setMediaPlaybackRequiresUserGesture(false);
              setContentView(w);
              w.loadUrl("file:///android_asset/index.html");
            }
            public void onWindowFocusChanged(boolean f) {
              super.onWindowFocusChanged(f);
              if (f) getWindow().getDecorView().setSystemUiVisibility(
                View.SYSTEM_UI_FLAG_FULLSCREEN | View.SYSTEM_UI_FLAG_HIDE_NAVIGATION | View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY);
            }
            protected void onPause() { super.onPause(); w.onPause(); w.pauseTimers(); }
            protected void onResume() { super.onResume(); w.onResume(); w.resumeTimers(); }
          }
          EOF

          cat > app/src/main/assets/index.html << 'EOF'
          <!DOCTYPE html><html><head><meta charset="utf-8">
          <meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
          <style>
          body{margin:0;overflow:hidden;font-family:sans-serif;color:#fff;user-select:none;touch-action:none}
          .b{position:fixed;bottom:18px;width:88px;height:88px;border-radius:50%;background:#0006;border:2px solid #fff8;display:flex;align-items:center;justify-content:center;font-size:30px;touch-action:none}
          .b:active{background:#fff5}
          #hud{font-size:18px!important;position:fixed;top:10px;left:16px;right:16px;display:flex;justify-content:space-between;font-size:20px;text-shadow:0 2px 4px #000}
          #spd{font-size:54px;font-weight:900;font-style:italic}#trk{width:150px;height:8px;background:#fff4}#bar{height:100%;width:0;background:repeating-linear-gradient(105deg,#d8ff3e 0 6px,transparent 6px 9px)}
          #ttl br{display:none}#ttl{font-size:40px;font-weight:900;font-style:italic;color:#ffc928;text-shadow:3px 3px 0 #b3121c}
          #info{font-size:18px;margin:8px}#clr i{display:inline-block;width:30px;height:30px;border-radius:50%;margin:0 4px;border:3px solid #fff}
          #shop button{margin:8px 6px;padding:8px 12px;border-radius:8px;border:2px solid #ffc928;background:#000a;color:#fff;font-size:15px}
          #go{margin-top:8px;font-size:24px;font-weight:bold;padding:10px 46px;border:0;border-radius:8px;background:#e01b24;color:#fff}
          #msg{position:fixed;inset:0;justify-content:flex-start!important;padding-top:24px;background:linear-gradient(#000c,#0002 70%,#0008);display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:30px;text-align:center}
          </style></head><body>
          <div style="position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at 50% 55%,transparent 45%,#000b)"></div>
          <div id="task" style="position:fixed;top:78px;width:100%;text-align:center;font-size:20px;font-weight:bold;color:#ffe066;text-shadow:0 2px 6px #000;pointer-events:none"></div>
          <div id="hud"><div><span id="spd">0</span> km/h<div id="trk"><div id="bar"></div></div></div><div id="sc"></div></div>
          <div class="b" id="L" style="left:28px">◀</div><div class="b" id="R" style="left:136px">▶</div>
          <div class="b" id="S" style="right:136px;font-size:16px">TORMOZ</div><div class="b" id="G" style="right:28px;font-size:22px">GAZ</div>
          <div class="b" id="N" style="right:82px;bottom:118px;font-size:18px;background:#06c8">NITRO</div>
          <div id="msg"><div id="ttl">DAMAS<br>TAKSI</div><div id="info">Yo‘lovchi yonida o‘ng qatorda to‘xtang</div><div id="clr"></div><button id="go">ISHNI BOSHLASH</button><div id="shop"><button id="ue"></button><button id="ub"></button></div></div>
          <script src="three.min.js"></script><script src="CopyShader.js"></script><script src="LuminosityHighPassShader.js"></script><script src="EffectComposer.js"></script><script src="RenderPass.js"></script><script src="ShaderPass.js"></script><script src="UnrealBloomPass.js"></script>
          <script>
          const T=THREE, $=i=>document.getElementById(i);
          const ren=new T.WebGLRenderer({antialias:true});
          ren.setPixelRatio(Math.min(devicePixelRatio,1.5)); ren.setSize(innerWidth,innerHeight);
          ren.shadowMap.enabled=true; ren.shadowMap.type=T.PCFSoftShadowMap;
          ren.toneMapping=T.ACESFilmicToneMapping; document.body.appendChild(ren.domElement);
          const sc=new T.Scene(); sc.fog=new T.Fog(0x3b2a3c,35,300);
          const cam=new T.PerspectiveCamera(62,innerWidth/innerHeight,.1,900);
          onresize=()=>{cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix();ren.setSize(innerWidth,innerHeight)};

          function tex(w,h,f){const c=document.createElement('canvas');c.width=w;c.height=h;f(c.getContext('2d'));const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.anisotropy=8;return t}
          function noise(g,w,h,base,cols,n){g.fillStyle=base;g.fillRect(0,0,w,h);for(let i=0;i<n;i++){g.fillStyle=cols[i%cols.length];g.fillRect(Math.random()*w,Math.random()*h,2,2)}}

          // Osmon, quyosh, yorug'lik
          sc.background=tex(4,256,g=>{const a=g.createLinearGradient(0,0,0,256);a.addColorStop(0,'#05081a');a.addColorStop(.36,'#2a2448');a.addColorStop(.52,'#d9793a');g.fillStyle=a;g.fillRect(0,0,4,256)});
          sc.add(new T.HemisphereLight(0xbfd8ff,0x221a22,.55));
          const sun=new T.DirectionalLight(0x9fb4ff,.55); sun.position.set(-30,35,15); sun.castShadow=true;
          sun.shadow.mapSize.set(1024,1024);
          Object.assign(sun.shadow.camera,{left:-30,right:30,top:60,bottom:-30}); sc.add(sun);

          // Burilishli yo'l
          const bend=s=>30*Math.sin(s/150)+14*Math.sin(s/63);
          const slope=s=>30/150*Math.cos(s/150)+14/63*Math.cos(s/63);
          const hill=s=>5*Math.sin(s/85)+2*Math.sin(s/37),hy=d=>hill(dist+d)-hill(dist);
          let dist=0;
          const cx=d=>bend(dist+d)-bend(dist)-slope(dist)*d;
          const ribbons=[];
          function ribbon(a,b,y,map){
            const N=120,p=new Float32Array((N+1)*6),n=new Float32Array((N+1)*6),uv=[],ix=[];
            for(let i=0;i<=N;i++){const d=i*3-15;uv.push(0,d/12,1,d/12);n[i*6+1]=n[i*6+4]=1;if(i<N){const k=i*2;ix.push(k,k+1,k+2,k+1,k+3,k+2)}}
            const g=new T.BufferGeometry();g.setAttribute('position',new T.BufferAttribute(p,3));g.setAttribute('normal',new T.BufferAttribute(n,3));
            g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));g.setIndex(ix);
            const m=new T.Mesh(g,new T.MeshStandardMaterial({map,roughness:.9}));m.receiveShadow=true;m.frustumCulled=false;sc.add(m);
            ribbons.push({g,p,a,b,y,N});
          }
          const road=tex(512,512,g=>{noise(g,512,512,'#333438',['#2a2b2e','#45464a','#3b3c40'],14000);
            g.fillStyle='#eee';g.fillRect(14,0,9,512);g.fillRect(489,0,9,512);
            for(const x of[98,201,303,406])g.fillRect(x,0,8,270)});
          const grass=tex(128,128,g=>noise(g,128,128,'#1b1c24',['#23242e','#14151b','#2c2a33'],2500));
          const rail=tex(16,16,g=>{g.fillStyle='#b9bec4';g.fillRect(0,0,16,16)});
          ribbon(-9,9,0,road); ribbon(-90,-9,-.03,grass); ribbon(9,90,-.03,grass);
          ribbon(-10,-9.75,.7,rail); ribbon(9.75,10,.7,rail);

          const std=(c,r=.5,m=0,e=0)=>new T.MeshStandardMaterial({color:c,roughness:r,metalness:m,emissive:e});
          function mesh(g,m,x,y,z,p,sh=true){const o=new T.Mesh(g,m);o.position.set(x,y,z);o.castShadow=sh;p.add(o);return o}

          // Mashina
          function side(pts,w,m,p){
            const s=new T.Shape();pts.forEach((q,i)=>i?s.lineTo(q[0],q[1]):s.moveTo(q[0],q[1]));
            const g=new T.ExtrudeGeometry(s,{depth:w,bevelEnabled:true,bevelSize:.09,bevelThickness:.09,bevelSegments:3});
            g.translate(0,0,-w/2);g.rotateY(Math.PI/2);return mesh(g,m,0,0,0,p);
          }
          const tire=std(0x111111,.9),chrome=std(0xd8dde2,.2,.9),glass=std(0x0c1622,.05,.9);
          function car(color){
            const c=new T.Group(),paint=std(color,.25,.6);c.wheels=[];c.paint=paint;
            side([[-2.15,.42],[2.15,.42],[2.2,.72],[1.9,.9],[.8,1.05],[-1.75,1.1],[-2.15,.98]],1.7,paint,c);
            side([[-1.35,1.08],[.85,1.08],[.2,1.56],[-.8,1.58]],1.5,glass,c);
            side([[-.85,1.58],[.22,1.56],[.05,1.66],[-.7,1.67]],1.45,paint,c);
            for(const x of[-.9,.9])for(const z of[-1.35,1.35]){
              const w=new T.Group();w.position.set(x,.42,z);c.add(w);c.wheels.push(w);
              mesh(new T.CylinderGeometry(.42,.42,.3,20),tire,0,0,0,w).rotation.z=Math.PI/2;
              mesh(new T.CylinderGeometry(.26,.26,.32,12),chrome,0,0,0,w).rotation.z=Math.PI/2;
              for(let k=0;k<3;k++)mesh(new T.BoxGeometry(.34,.5,.06),tire,0,0,0,w).rotation.x=k*Math.PI/3;
            }
            for(const x of[-.6,.6]){
              mesh(new T.BoxGeometry(.42,.14,.08),std(0xff2020,.3,0,0x990000),x,.85,2.25,c,false);
              mesh(new T.BoxGeometry(.4,.14,.08),std(0xffffff,.3,0,0x999977),x,.7,-2.27,c,false);
              mesh(new T.CylinderGeometry(.09,.09,.2,10),chrome,x,.45,2.22,c).rotation.x=Math.PI/2;
            }
            mesh(new T.BoxGeometry(1.8,.08,.35),paint,0,1.32,1.95,c);
            for(const x of[-.6,.6])mesh(new T.BoxGeometry(.08,.22,.12),tire,x,1.18,1.95,c);
            mesh(new T.BoxGeometry(.5,.16,.04),std(0xffffff),0,.62,2.26,c,false);
            sc.add(c);return c;
          }
          function van(color){
            const c=new T.Group(),paint=std(color,.28,.45);c.wheels=[];c.paint=paint;
            side([[-1.85,.5],[1.8,.5],[1.95,1.05],[1.7,1.4],[1.15,2.2],[-1.6,2.3],[-1.85,2.05]],1.65,paint,c);
            const dark=std(0x070b12,.08,.9);
            mesh(new T.BoxGeometry(1.45,.72,.04),dark,0,1.7,1.96,c,false);
            for(const x of[-.92,.92])for(const z of[-.35,.65])mesh(new T.BoxGeometry(.04,.55,.85),dark,x,1.7,z,c,false);
            mesh(new T.BoxGeometry(1.85,.26,.2),tire,0,.55,1.92,c);
            mesh(new T.BoxGeometry(.8,.12,.04),tire,0,1.18,1.96,c,false);
            for(const x of[-.82,.82])for(const z of[-1.25,1.25]){
              const w=new T.Group();w.position.set(x,.38,z);c.add(w);c.wheels.push(w);
              mesh(new T.CylinderGeometry(.38,.38,.26,18),tire,0,0,0,w).rotation.z=Math.PI/2;
              mesh(new T.CylinderGeometry(.2,.2,.28,10),chrome,0,0,0,w).rotation.z=Math.PI/2;
            }
            for(const x of[-.82,.82])mesh(new T.BoxGeometry(.18,.55,.1),new T.MeshBasicMaterial({color:0xff2a1a}),x,1.08,1.95,c,false);
            sc.add(c);return c;
          }
          const me=van(0xeadfc4);
          const traffic=[0x1452a8,0xe8e8e8,0x15161a,0xe0a100,0x1d7a4a,0x777f8a,0x8a1f5c,0x2bb3c0].map(c=>({o:car(c)}));

          // Daraxtlar va chiroq ustunlari
          const items=[];
          const bark=std(0x5a3b22,1),leaf=[std(0x254d22,1),std(0x35662a,1),std(0x1c3d24,1)];
          for(let i=0;i<0;i++){
            const t=new T.Group(),m=leaf[i%3];
            mesh(new T.CylinderGeometry(.2,.32,2,7),bark,0,1,0,t,false);
            for(let k=0;k<3;k++)mesh(new T.ConeGeometry(1.8-k*.4,2.2,9),m,0,2.6+k*1.1,0,t,false);
            t.scale.setScalar(.8+Math.random()*.8);sc.add(t);
            items.push({o:t,d:i*5,off:(i%2?1:-1)*(11+Math.random()*30)});
          }
          for(let i=0;i<10;i++){
            const l=new T.Group(),s=i%2?1:-1;
            mesh(new T.CylinderGeometry(.09,.13,7,8),chrome,0,3.5,0,l);
            mesh(new T.BoxGeometry(2,.1,.1),chrome,-s,7,0,l);
            mesh(new T.BoxGeometry(.6,.18,.3),std(0xfff0c0,.3,0,0xffcc66),-s*2,6.93,0,l,false);
            sc.add(l);items.push({o:l,d:i*35,off:s*10.6});
          }
          for(let i=0;i<22;i++){
            const h=25+Math.random()*45;
            mesh(new T.ConeGeometry(h*1.5,h,7),std(0x141a2e,1),(i-11)*38+Math.random()*20,h/2-3,-345-Math.random()*30,sc,false);
          }

          // Osmon aksi (yaltiroq kuzov)
          const env=tex(256,128,g=>{const a=g.createLinearGradient(0,0,0,128);a.addColorStop(0,'#1d3f72');a.addColorStop(.48,'#ffe0bd');a.addColorStop(.52,'#444444');a.addColorStop(1,'#111111');g.fillStyle=a;g.fillRect(0,0,256,128);g.fillStyle='#fff';for(let i=0;i<6;i++)g.fillRect(i*45,30,18,8)});
          env.mapping=T.EquirectangularReflectionMapping;
          const rt=new T.PMREMGenerator(ren).fromEquirectangular(env).texture;
          sc.traverse(o=>{if(o.isMesh&&o.material.metalness>.5){o.material.envMap=rt;o.material.needsUpdate=true}});
          // Shahar binolari
          const win=tex(64,128,g=>{g.fillStyle='#2b3142';g.fillRect(0,0,64,128);for(let y=6;y<122;y+=12)for(let x=6;x<58;x+=13){g.fillStyle=Math.random()<.4?'#ffd978':'#56688a';g.fillRect(x,y,8,7)}});
          const wall=new T.MeshStandardMaterial({map:win,roughness:.6,emissive:0xffffff,emissiveMap:win,emissiveIntensity:.9});
          for(let i=0;i<40;i++){const b=new T.Group(),h=10+Math.random()*24;mesh(new T.BoxGeometry(9,h,9),wall,0,h/2,0,b,false);mesh(new T.BoxGeometry(.25,h*.7,.25),new T.MeshBasicMaterial({color:[0x22e0ff,0xff2d75,0xffb020][i%3]}),(i%2?-4.6:4.6),h*.45,4.6,b,false);sc.add(b);items.push({o:b,d:i*8.7,off:(i%2?1:-1)*(18+Math.random()*4)})}
          // Nitro olovi
          const flames=[-.6,.6].map(px=>{const f=mesh(new T.ConeGeometry(.14,1.1,10),new T.MeshBasicMaterial({color:0x33bbff}),px,.45,2.85,me,false);f.rotation.x=Math.PI/2;f.visible=false;return f});
          let count=0;
          const big=document.createElement('div');big.style.cssText='position:fixed;top:28%;width:100%;text-align:center;font-size:72px;font-weight:900;text-shadow:0 4px 12px #000;pointer-events:none';document.body.appendChild(big);

          // Chiroq nurlari
          const glowT=tex(64,64,g=>{const a=g.createRadialGradient(32,32,0,32,32,32);a.addColorStop(0,'rgba(255,255,255,1)');a.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=a;g.fillRect(0,0,64,64)});
          const add=(c,o)=>({map:glowT,color:c,transparent:true,opacity:o,blending:T.AdditiveBlending,depthWrite:false});
          function glow(p,c,x,y,z,w,h,o=.9){const g=new T.Sprite(new T.SpriteMaterial(add(c,o)));g.position.set(x,y,z);g.scale.set(w,h,1);p.add(g)}
          function streak(p,c,x,z,w,l){const m=mesh(new T.PlaneGeometry(w,l),new T.MeshBasicMaterial(add(c,.45)),x,.03,z,p,false);m.rotation.x=-Math.PI/2}
          items.forEach(it=>{if(Math.abs(it.off)<12){const s=Math.sign(it.off);glow(it.o,0xffc870,-s*2,6.9,0,3.5,3.5);streak(it.o,0xffa040,-s*3.5,1,1.3,14)}});
          // Svetofor
          for(let i=0;i<3;i++){const g=new T.Group();mesh(new T.CylinderGeometry(.12,.12,6,8),chrome,7.4,3,0,g);mesh(new T.BoxGeometry(5,.12,.12),chrome,5,6,0,g);
          for(const px of[3,5]){mesh(new T.BoxGeometry(.9,.4,.3),tire,px,5.7,0,g);glow(g,0x30ff90,px,5.7,.3,1.6,1.6);streak(g,0x30ff90,px,1,.6,9)}sc.add(g);items.push({o:g,d:80+i*115,off:0})}
          // Orqa chiroq nuri va davlat raqami
          for(const px of[-.82,.82]){glow(me,0xff5030,px,1.15,2.1,1.1,1.1,.8);streak(me,0xff1a1a,px,5,.5,6)}
          const plate=tex(256,64,g=>{g.fillStyle='#f4f4f4';g.fillRect(0,0,256,64);g.fillStyle='#111';g.font='bold 34px sans-serif';g.textAlign='center';g.fillText('01 S 777 UN',128,44)});
          mesh(new T.PlaneGeometry(.85,.22),new T.MeshBasicMaterial({map:plate}),0,.95,1.99,me,false);
          streak(me,0xff1a1a,0,4,2.2,4.5);
          // Neon peshlavhalar
          const names=['TELEFON','GULLAR','NON','DORIXONA',"LAG'MON",'CHOYXONA','MEBEL','SOMSA','KITOB'],cols=['#ffc21a','#ff2d75','#22e0ff','#36ff8a','#ff6a1a'];
          const signs=names.map((n,i)=>{const col=cols[i%5],h=n.length*60+20;const t=tex(80,h,g=>{g.fillStyle='#14101c';g.fillRect(0,0,80,h);g.strokeStyle=g.fillStyle=col;g.lineWidth=7;g.strokeRect(4,4,72,h-8);g.font='bold 52px sans-serif';g.textAlign='center';g.shadowColor=col;g.shadowBlur=12;[...n].forEach((ch,j)=>g.fillText(ch,40,62+j*60))});return{t,col,n:n.length}});
          for(let i=0;i<36;i++){const q=signs[i%9],side_=i%2?1:-1,g=new T.Group(),H=q.n*.62;
            mesh(new T.PlaneGeometry(1.15,H),new T.MeshBasicMaterial({map:q.t,side:T.DoubleSide}),0,3+H/2+Math.random()*2,0,g,false);
            glow(g,q.col,0,3+H/2,-.2,3,H*1.4,.3);streak(g,q.col,-side_*2.6,0,.9,11);
            sc.add(g);items.push({o:g,d:i*9.7,off:side_*(11+Math.random())})}
          // Yo'l ustidagi gulchiroqlar
          for(let i=0;i<12;i++){const g=new T.Group();for(let j=-7;j<=7;j++)glow(g,0xffd890,j,7.6+j*j*.02,0,.35,.35,1);sc.add(g);items.push({o:g,d:i*29,off:0})}
          // Tunnel
          for(let i=0;i<14;i++){const g=new T.Group(),lit=new T.MeshBasicMaterial({color:i%2?0x22e0ff:0xff2d75});
            for(const px of[-10.4,10.4]){mesh(new T.BoxGeometry(.7,9,1.4),std(0x2a2c36,.8),px,4.5,0,g,false);mesh(new T.BoxGeometry(.12,7,.15),lit,px*.96,4,.7,g,false)}
            mesh(new T.BoxGeometry(21.5,.8,1.4),std(0x2a2c36,.8),0,9.2,0,g,false);mesh(new T.BoxGeometry(18,.14,.15),lit,0,8.75,.7,g,false);
            sc.add(g);items.push({o:g,d:220+i*5,off:0})}
          // Uzoqdagi minora
          const tw=new T.MeshBasicMaterial({color:0x4a3828,fog:false});
          mesh(new T.CylinderGeometry(2.2,4.5,46,12),tw,0,23,-290,sc,false);mesh(new T.CylinderGeometry(4,3,5,12),tw,0,47,-290,sc,false);
          glow(sc,0xffb060,0,8,-280,110,55,.55);
          // Qarshidan keladigan mashina chiroqlari
          traffic.forEach(t=>{for(const px of[-.6,.6])glow(t.o,0xfff2d0,px,.75,-2.4,1.3,1.3)});

          // Ho'l asfalt: yarim shaffof yo'l va ostidagi akslar
          const wet=sc.children.find(o=>o.geometry===ribbons[0].g).material;
          Object.assign(wet,{transparent:true,opacity:.7,roughness:.18,metalness:.45,envMap:rt});wet.needsUpdate=true;
          function mirror(o){const m=o.clone();m.scale.y=-1;m.traverse(c=>c.castShadow=false);sc.add(m);return m}
          const myMir=mirror(me);traffic.forEach(t=>t.m=mirror(t.o));
          // Ko'lmaklar
          wet.alphaMap=tex(256,256,g=>{g.fillStyle='rgb(0,215,0)';g.fillRect(0,0,256,256);for(let i=0;i<45;i++){const px=20+Math.random()*216,py=30+Math.random()*196,rad=8+Math.random()*24,a=g.createRadialGradient(px,py,0,px,py,rad);a.addColorStop(0,'rgba(0,100,0,1)');a.addColorStop(1,'rgba(0,100,0,0)');g.fillStyle=a;g.fillRect(px-rad,py-rad,rad*2,rad*2)}});
          wet.opacity=1;wet.needsUpdate=true;
          // Nur taralishi (bloom)
          const composer=new T.EffectComposer(ren);composer.addPass(new T.RenderPass(sc,cam));
          composer.addPass(new T.UnrealBloomPass(new T.Vector2(innerWidth/2,innerHeight/2),.75,.55,.72));
          addEventListener('resize',()=>composer.setSize(innerWidth,innerHeight));

          // Yomg'ir
          const RN=700,rp=new Float32Array(RN*6),drops=[];
          for(let i=0;i<RN;i++)drops.push([Math.random()*40-20,Math.random()*14,8-Math.random()*50]);
          const rg=new T.BufferGeometry();rg.setAttribute('position',new T.BufferAttribute(rp,3));
          const rain=new T.LineSegments(rg,new T.LineBasicMaterial({color:0xaac4ff,transparent:true,opacity:.35}));rain.frustumCulled=false;sc.add(rain);

          // Boshqaruv va ovoz
          const k={};
          for(const id of['L','R','G','S','N']){
            const e=$(id),set=v=>ev=>{ev.preventDefault();k[id]=v};
            e.onpointerdown=set(1);e.onpointerup=e.onpointercancel=e.onpointerleave=set(0);
          }
          let au,osc,vol;
          function sound(){
            if(au)return au.resume();
            au=new AudioContext();osc=au.createOscillator();vol=au.createGain();const f=au.createBiquadFilter();
            osc.type='sawtooth';f.frequency.value=420;vol.gain.value=0;osc.connect(f);f.connect(vol);vol.connect(au.destination);osc.start();
          }

          // O'yin
          let v=0,x=0,score=0,run=false,best=+localStorage.best||0;
          function reset(){v=20;x=0;score=0;traffic.forEach((t,i)=>spawn(t,45+i*28))}
          function spawn(t,d){t.d=d;t.x=[-6.6,-3.3,0,3.3][Math.random()*4|0];t.v=(t.x<0?-1:1)*(12+Math.random()*10)}
          let nitro=50,money=0;
          const coins=[],gold=std(0xffc400,.25,.8,0x664400);
          for(let i=0;i<8;i++){const o=mesh(new T.CylinderGeometry(.6,.6,.12,20),gold,0,1,0,sc);o.rotation.x=Math.PI/2;coins.push({o,d:30+i*30,x:[-3.8,0,3.8][i%3]})}
          for(const col of[0xeadfc4,0xff7a00,0xc4101c,0x1256d6,0xf2b705,0x111111,0xf4f4f4]){const i=document.createElement('i');i.style.background='#'+col.toString(16).padStart(6,'0');i.onclick=()=>me.paint.color.setHex(col);$('clr').appendChild(i)}
          $('go').onclick=()=>{sound();reset();nitro=50;money=0;v=0;count=3;run=true;fuel=100;earned=0;trips=0;x=6.6;newPick();$('msg').style.display='none'};
          reset();v=0;

          // Taksi
          coins.forEach(c=>sc.remove(c.o));coins.length=0;
          const sv=Object.assign({m:0,e:0,b:0},JSON.parse(localStorage.taxi||'{}'));
          const save=()=>localStorage.taxi=JSON.stringify(sv);
          const mark=new T.Group();sc.add(mark);
          const ringM=new T.MeshBasicMaterial({color:0x30ff70});
          const ring=mesh(new T.TorusGeometry(1.7,.14,8,32),ringM,0,.1,0,mark,false);ring.rotation.x=Math.PI/2;
          const beam=mesh(new T.CylinderGeometry(1.5,1.5,7,20,1,true),new T.MeshBasicMaterial({color:0x30ff70,transparent:true,opacity:.18,side:T.DoubleSide,depthWrite:false}),0,3.5,0,mark,false);
          const man=new T.Group();mark.add(man);man.position.x=2.2;
          mesh(new T.CylinderGeometry(.28,.36,1.1,10),std(0x2a6fd6),0,1.05,0,man);mesh(new T.SphereGeometry(.27,12,12),std(0xe0a67a),0,1.88,0,man);
          for(const px of[-.15,.15])mesh(new T.BoxGeometry(.18,.55,.2),std(0x15161a),px,.27,0,man);
          const hand=mesh(new T.BoxGeometry(.13,.8,.13),std(0x2a6fd6),-.45,1.65,0,man);
          const places=['Chorsu bozori','Vokzal','Aeroport','Universitet','To‘yxona','Markaziy shifoxona','Sergeli','Yunusobod'];
          let job,fuel=100,earned=0,trips=0,fare=0,note='',noteT=0;
          const say=t=>{note=t;noteT=2.5};
          function newPick(){job={drop:false,d:110+Math.random()*100};fare=0;man.visible=true;ringM.color.set(0x30ff70);beam.material.color.set(0x30ff70)}
          function arrive(){
            if(!job.drop){const d=250+Math.random()*500;job={drop:true,d,time:d/13+10,to:places[Math.random()*places.length|0]};fare=Math.round(d*30/500)*500;man.visible=false;ringM.color.set(0xffc400);beam.material.color.set(0xffc400);say('Yo‘lovchi chiqdi: '+job.to+'ga!')}
            else{const tip=job.time>0?Math.round(job.time)*200:0,pay=(job.time>0?fare:Math.round(fare/2))+tip;sv.m+=pay;earned+=pay;trips++;save();say('+'+pay+' so‘m'+(tip?' (choychaqa bilan)':' (kechikdingiz)'));newPick()}
          }
          function taxi(dt){
            noteT-=dt;fuel-=v*dt*(.055-sv.b*.008);job.d-=v*dt;if(job.drop)job.time-=dt;
            if(Math.abs(job.d)<7&&x>4.5&&v<4)arrive();
            else if(job.d<-12){job.d+=130;say('O‘tib ketdingiz! Oldinda to‘xtang')}
            if(fuel<=0){run=false;v=0;$('ttl').textContent='YOQILG‘I TUGADI';$('info').textContent='Smena: '+earned+' so‘m, '+trips+' ta safar';$('msg').style.display='flex';shop()}
          }
          function shop(){
            for(const[id,key,name] of[['ue','e','Dvigatel'],['ub','b','Tejamkor bak']]){
              const price=(sv[key]+1)*40000,b=$(id);b.textContent=sv[key]>=4?name+': MAX':name+' '+(sv[key]+1)+' — '+price+' so‘m';
              b.onclick=()=>{if(sv[key]<4&&sv.m>=price){sv.m-=price;sv[key]++;save();shop()}};
            }
          }
          shop();newPick();

          let last=performance.now();
          function loop(now){
            requestAnimationFrame(loop);
            const dt=Math.min((now-last)/1000,.05);last=now;
            if(run&&count>0){count-=dt;big.textContent=count>0?Math.ceil(count):''}
            flames.forEach(f=>f.visible=false);
            if(run&&count<=0){
              const level=1+(dist/800|0); big.textContent=dist%800<60&&level>1?level+'-BOSQICH':'';
              const boost=k.N&&nitro>0; flames.forEach(f=>{f.visible=!!boost;f.scale.y=.7+Math.random()*.7}); if(boost)nitro=Math.max(0,nitro-25*dt);
              v+=(k.S?-45:boost?30*(1-v/105):k.G?(15+sv.e*3)*(1-v/(55+sv.e*7)):-5)*dt; v=Math.max(0,v);
              for(const c of coins){c.d-=v*dt;if(Math.abs(c.d)<3&&Math.abs(c.x-x)<1.6){money++;score+=100;nitro=Math.min(100,nitro+15);c.d=-20}if(c.d<-15){c.d+=240;c.x=[-3.8,0,3.8][Math.random()*3|0]}}
              const steer=(k.R?1:0)-(k.L?1:0);
              x+=steer*Math.min(v/4,9)*dt; x-=slope(dist+8)*v*v*.0006*dt;
              if(Math.abs(x)>8){x=Math.sign(x)*8;v*=1-.8*dt}
              dist+=v*dt; score+=v*dt*(v>50?2:1);
              me.rotation.y+=(-steer*.1-me.rotation.y)*8*dt;
              me.rotation.z+=(steer*.035-me.rotation.z)*6*dt;
              for(const t of traffic){
                t.d-=(v-t.v-level*1.5)*dt;
                if(t.d<-20)spawn(t,190+Math.random()*60);
                if(t.d>270)t.d=270;
                if(Math.abs(t.d)<4.3&&Math.abs(t.x-x)<1.85){v*=.25;sv.m=Math.max(0,sv.m-3000);fare=Math.round(fare*.8);say('Urildingiz! −3000 so‘m');spawn(t,170);save();navigator.vibrate&&navigator.vibrate(300)}
              }
            }
            for(const r of ribbons){
              for(let i=0;i<=r.N;i++){const d=i*3-15,c=cx(d);const h=r.y+hy(d);r.p.set([c+r.a,h,-d,c+r.b,h,-d],i*6)}
              r.g.attributes.position.needsUpdate=true;
            }
            road.offset.y=grass.offset.y=(dist/12)%1;
            me.position.x=x; me.wheels.forEach(w=>w.rotation.x-=v*dt/.42);
            for(const t of traffic){
              t.o.position.set(cx(t.d)+t.x,hy(t.d),-t.d);
              t.o.rotation.y=-Math.atan(slope(dist+t.d)-slope(dist))+(t.v<0?Math.PI:0);
              t.o.wheels.forEach(w=>w.rotation.x-=t.v*dt/.42);
            }
            for(const it of items){
              if(run&&count<=0){it.d-=v*dt;if(it.d<-15)it.d+=350}
              it.o.position.set(cx(it.d)+it.off,hy(it.d),-it.d);
            }
            if(run&&count<=0)taxi(dt);
            mark.position.set(cx(job.d)+7,hy(job.d),-job.d);hand.rotation.z=.5+Math.sin(now/150)*.35;
            coins.forEach(c=>{c.o.position.set(cx(c.d)+c.x,1+hy(c.d),-c.d);c.o.rotation.z+=3*dt});
            if(run){const q=k.N&&nitro>0&&count<=0?.07:0;cam.position.set(x*.7+(Math.random()-.5)*q,4.4+(Math.random()-.5)*q,9.6);cam.lookAt(x*.85,1.2,-8)}
            else{const a=now/2500;cam.position.set(x+Math.sin(a)*7,2.6,Math.cos(a)*7);cam.lookAt(x,1.6,0)}
            cam.fov=60+v*.14; cam.updateProjectionMatrix();
            if(au){osc.frequency.value=45+(v%22)*4+v;vol.gain.value=run?.07:0}
            $('spd').textContent=v*3.6|0; $('sc').textContent=sv.m+' so‘m  ⛽'+Math.max(0,fuel|0)+'%';
            if(run&&count<=0)big.textContent='';
            $('task').textContent=!run?'':noteT>0?note:(job.drop?'📍 '+job.to+'  '+Math.max(0,job.d|0)+' m  ⏱ '+Math.max(0,job.time|0):'🙋 Yo‘lovchi: '+Math.max(0,job.d|0)+' m')+'  → o‘ng qator';
            myMir.position.set(me.position.x,0,0);myMir.rotation.set(0,me.rotation.y,-me.rotation.z);
            traffic.forEach(t=>{t.m.position.copy(t.o.position);t.m.rotation.y=t.o.rotation.y});
            drops.forEach((p,i)=>{p[1]-=22*dt;p[2]+=v*dt*.6;if(p[1]<0)p[1]+=14;if(p[2]>8)p[2]-=50;rp.set([p[0],p[1],p[2],p[0],p[1]+.55,p[2]-v*.012],i*6)});rg.attributes.position.needsUpdate=true;
            $('bar').style.width=Math.min(100,v*3.6/3.8)+'%';
            composer.render();
          }
          requestAnimationFrame(loop);
          </script></body></html>
          EOF
      - name: APK yig'ish
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: damas-taksi
          path: app/build/outputs/apk/debug/app-debug.apk
