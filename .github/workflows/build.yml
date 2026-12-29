name: Sunnatilla Poygasi APK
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
          mkdir -p app/src/main/java/uz/jarvis/poyga app/src/main/assets app/src/main/res/drawable
          curl -fsSL https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js -o app/src/main/assets/three.min.js

          cat > settings.gradle << 'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF

          cat > app/build.gradle << 'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
            namespace 'uz.jarvis.poyga'
            compileSdk 34
            defaultConfig { applicationId 'uz.jarvis.poyga'; minSdk 24; targetSdk 34; versionCode 1; versionName '1.0' }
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
            <application android:label="Sunnatilla Poygasi" android:icon="@drawable/icon" android:hardwareAccelerated="true">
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

          cat > app/src/main/java/uz/jarvis/poyga/MainActivity.java << 'EOF'
          package uz.jarvis.poyga;
          import android.app.Activity;
          import android.os.Bundle;
          import android.view.View;
          import android.webkit.WebView;
          public class MainActivity extends Activity {
            WebView w;
            protected void onCreate(Bundle b) {
              super.onCreate(b);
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
          .b{position:fixed;bottom:18px;width:84px;height:84px;border-radius:50%;background:#0006;border:2px solid #fff8;display:flex;align-items:center;justify-content:center;font-size:30px;touch-action:none}
          .b:active{background:#fff5}
          #hud{position:fixed;top:10px;left:16px;right:16px;display:flex;justify-content:space-between;font-size:20px;text-shadow:0 2px 4px #000}
          #spd{font-size:40px;font-weight:bold}
          #ttl{font-size:44px;font-weight:900;font-style:italic;color:#ffc928;text-shadow:3px 3px 0 #b3121c}
          #info{font-size:18px;margin:8px}#clr i{display:inline-block;width:38px;height:38px;border-radius:50%;margin:0 8px;border:3px solid #fff}
          #go{margin-top:14px;font-size:24px;font-weight:bold;padding:10px 46px;border:0;border-radius:8px;background:#e01b24;color:#fff}
          #msg{position:fixed;inset:0;justify-content:flex-start!important;padding-top:24px;background:linear-gradient(#000c,#0002 70%,#0008);display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:30px;text-align:center}
          </style></head><body>
          <div id="hud"><div><span id="spd">0</span> km/soat</div><div id="sc"></div></div>
          <div class="b" id="L" style="left:18px">◀</div><div class="b" id="R" style="left:122px">▶</div>
          <div class="b" id="S" style="right:122px;font-size:18px">TORMOZ</div><div class="b" id="G" style="right:18px;font-size:22px">GAZ</div>
          <div class="b" id="N" style="right:70px;bottom:118px;font-size:18px;background:#06c8">NITRO</div>
          <div id="msg"><div id="ttl">SUNNATILLA<br>POYGASI</div><div id="info">Mashina rangini tanlang</div><div id="clr"></div><button id="go">BOSHLASH</button></div>
          <script src="three.min.js"></script>
          <script>
          const T=THREE, $=i=>document.getElementById(i);
          const ren=new T.WebGLRenderer({antialias:true});
          ren.setPixelRatio(Math.min(devicePixelRatio,1.5)); ren.setSize(innerWidth,innerHeight);
          ren.shadowMap.enabled=true; ren.shadowMap.type=T.PCFSoftShadowMap;
          ren.toneMapping=T.ACESFilmicToneMapping; document.body.appendChild(ren.domElement);
          const sc=new T.Scene(); sc.fog=new T.Fog(0xe9b98c,60,330);
          const cam=new T.PerspectiveCamera(62,innerWidth/innerHeight,.1,900);
          onresize=()=>{cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix();ren.setSize(innerWidth,innerHeight)};

          function tex(w,h,f){const c=document.createElement('canvas');c.width=w;c.height=h;f(c.getContext('2d'));const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.anisotropy=8;return t}
          function noise(g,w,h,base,cols,n){g.fillStyle=base;g.fillRect(0,0,w,h);for(let i=0;i<n;i++){g.fillStyle=cols[i%cols.length];g.fillRect(Math.random()*w,Math.random()*h,2,2)}}

          // Osmon, quyosh, yorug'lik
          sc.background=tex(4,256,g=>{const a=g.createLinearGradient(0,0,0,256);a.addColorStop(0,'#1d3f72');a.addColorStop(.35,'#7597bd');a.addColorStop(.52,'#e9b98c');g.fillStyle=a;g.fillRect(0,0,4,256)});
          sc.add(new T.HemisphereLight(0xbfd8ff,0x40502a,.85));
          const sun=new T.DirectionalLight(0xffd3a0,1.3); sun.position.set(-30,35,15); sun.castShadow=true;
          sun.shadow.mapSize.set(1024,1024);
          Object.assign(sun.shadow.camera,{left:-30,right:30,top:60,bottom:-30}); sc.add(sun);

          // Burilishli yo'l
          const bend=s=>18*Math.sin(s/170)+9*Math.sin(s/71);
          const slope=s=>18/170*Math.cos(s/170)+9/71*Math.cos(s/71);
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
            for(const x of[168,336])g.fillRect(x,0,8,270)});
          const grass=tex(128,128,g=>noise(g,128,128,'#4d6b2c',['#3f5a22','#5f7d34','#6d7a35'],2500));
          const rail=tex(16,16,g=>{g.fillStyle='#b9bec4';g.fillRect(0,0,16,16)});
          ribbon(-6,6,0,road); ribbon(-90,-6,-.03,grass); ribbon(6,90,-.03,grass);
          ribbon(-7,-6.75,.7,rail); ribbon(6.75,7,.7,rail);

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
          const me=car(0xc4101c);
          const traffic=[0x1452a8,0xe8e8e8,0x15161a,0xe0a100,0x1d7a4a,0x777f8a].map(c=>({o:car(c)}));

          // Daraxtlar va chiroq ustunlari
          const items=[];
          const bark=std(0x5a3b22,1),leaf=[std(0x254d22,1),std(0x35662a,1),std(0x1c3d24,1)];
          for(let i=0;i<70;i++){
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
            sc.add(l);items.push({o:l,d:i*35,off:s*7.6});
          }
          for(let i=0;i<22;i++){
            const h=25+Math.random()*45;
            mesh(new T.ConeGeometry(h*1.5,h,7),std(0x56627e,1),(i-11)*38+Math.random()*20,h/2-3,-345-Math.random()*30,sc,false);
          }

          // Osmon aksi (yaltiroq kuzov)
          const env=tex(256,128,g=>{const a=g.createLinearGradient(0,0,0,128);a.addColorStop(0,'#1d3f72');a.addColorStop(.48,'#ffe0bd');a.addColorStop(.52,'#444444');a.addColorStop(1,'#111111');g.fillStyle=a;g.fillRect(0,0,256,128);g.fillStyle='#fff';for(let i=0;i<6;i++)g.fillRect(i*45,30,18,8)});
          env.mapping=T.EquirectangularReflectionMapping;
          const rt=new T.PMREMGenerator(ren).fromEquirectangular(env).texture;
          sc.traverse(o=>{if(o.isMesh&&o.material.metalness>.5){o.material.envMap=rt;o.material.needsUpdate=true}});
          // Shahar binolari
          const win=tex(64,128,g=>{g.fillStyle='#2b3142';g.fillRect(0,0,64,128);for(let y=6;y<122;y+=12)for(let x=6;x<58;x+=13){g.fillStyle=Math.random()<.4?'#ffd978':'#56688a';g.fillRect(x,y,8,7)}});
          const wall=new T.MeshStandardMaterial({map:win,roughness:.6,emissive:0xffffff,emissiveMap:win,emissiveIntensity:.25});
          for(let i=0;i<28;i++){const b=new T.Group(),h=10+Math.random()*24;mesh(new T.BoxGeometry(9,h,9),wall,0,h/2,0,b,false);sc.add(b);items.push({o:b,d:i*12.5,off:(i%2?1:-1)*(46+Math.random()*12)})}
          // Nitro olovi
          const flames=[-.6,.6].map(px=>{const f=mesh(new T.ConeGeometry(.14,1.1,10),new T.MeshBasicMaterial({color:0x33bbff}),px,.45,2.85,me,false);f.rotation.x=Math.PI/2;f.visible=false;return f});
          let count=0;
          const big=document.createElement('div');big.style.cssText='position:fixed;top:28%;width:100%;text-align:center;font-size:72px;font-weight:900;text-shadow:0 4px 12px #000;pointer-events:none';document.body.appendChild(big);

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
          function reset(){v=20;x=0;score=0;traffic.forEach((t,i)=>spawn(t,45+i*35))}
          function spawn(t,d){t.d=d;t.x=[-3.8,0,3.8][Math.random()*3|0];t.v=14+Math.random()*12}
          let nitro=50,money=0;
          const coins=[],gold=std(0xffc400,.25,.8,0x664400);
          for(let i=0;i<8;i++){const o=mesh(new T.CylinderGeometry(.6,.6,.12,20),gold,0,1,0,sc);o.rotation.x=Math.PI/2;coins.push({o,d:30+i*30,x:[-3.8,0,3.8][i%3]})}
          for(const col of[0xc4101c,0x1256d6,0xf2b705,0x111111,0xf4f4f4]){const i=document.createElement('i');i.style.background='#'+col.toString(16).padStart(6,'0');i.onclick=()=>me.paint.color.setHex(col);$('clr').appendChild(i)}
          $('go').onclick=()=>{sound();reset();nitro=50;money=0;v=0;count=3;run=true;$('msg').style.display='none'};
          reset();v=0;

          let last=performance.now();
          function loop(now){
            requestAnimationFrame(loop);
            const dt=Math.min((now-last)/1000,.05);last=now;
            if(run&&count>0){count-=dt;big.textContent=count>0?Math.ceil(count):''}
            flames.forEach(f=>f.visible=false);
            if(run&&count<=0){
              const level=1+(dist/800|0); big.textContent=dist%800<60&&level>1?level+'-BOSQICH':'';
              const boost=k.N&&nitro>0; flames.forEach(f=>{f.visible=!!boost;f.scale.y=.7+Math.random()*.7}); if(boost)nitro=Math.max(0,nitro-25*dt);
              v+=(k.S?-45:boost?30*(1-v/105):k.G?16*(1-v/85):-5)*dt; v=Math.max(0,v);
              for(const c of coins){c.d-=v*dt;if(Math.abs(c.d)<3&&Math.abs(c.x-x)<1.6){money++;score+=100;nitro=Math.min(100,nitro+15);c.d=-20}if(c.d<-15){c.d+=240;c.x=[-3.8,0,3.8][Math.random()*3|0]}}
              const steer=(k.R?1:0)-(k.L?1:0);
              x+=steer*Math.min(v/4,9)*dt; x-=slope(dist+8)*v*v*.0006*dt;
              if(Math.abs(x)>5){x=Math.sign(x)*5;v*=1-.8*dt}
              dist+=v*dt; score+=v*dt*(v>50?2:1);
              me.rotation.y+=(-steer*.1-me.rotation.y)*8*dt;
              me.rotation.z+=(steer*.035-me.rotation.z)*6*dt;
              for(const t of traffic){
                t.d-=(v-t.v-level*1.5)*dt;
                if(t.d<-20)spawn(t,190+Math.random()*60);
                if(t.d>270)t.d=270;
                if(Math.abs(t.d)<4.3&&Math.abs(t.x-x)<1.85){
                  run=false;best=Math.max(best,score|0);localStorage.best=best;
                  navigator.vibrate&&navigator.vibrate(300);
                  $('ttl').textContent='AVARIYA!';$('info').textContent='Ochko: '+(score|0)+'  Tanga: '+money+'  Rekord: '+best;$('go').textContent='QAYTA O\u2019YNASH';
                  $('msg').style.display='flex';v=0;
                }
              }
            }
            for(const r of ribbons){
              for(let i=0;i<=r.N;i++){const d=i*3-15,c=cx(d);r.p.set([c+r.a,r.y,-d,c+r.b,r.y,-d],i*6)}
              r.g.attributes.position.needsUpdate=true;
            }
            road.offset.y=grass.offset.y=(dist/12)%1;
            me.position.x=x; me.wheels.forEach(w=>w.rotation.x-=v*dt/.42);
            for(const t of traffic){
              t.o.position.set(cx(t.d)+t.x,0,-t.d);
              t.o.rotation.y=-Math.atan(slope(dist+t.d)-slope(dist));
              t.o.wheels.forEach(w=>w.rotation.x-=t.v*dt/.42);
            }
            for(const it of items){
              if(run&&count<=0){it.d-=v*dt;if(it.d<-15)it.d+=350}
              it.o.position.set(cx(it.d)+it.off,0,-it.d);
            }
            coins.forEach(c=>{c.o.position.set(cx(c.d)+c.x,1,-c.d);c.o.rotation.z+=3*dt});
            if(run){const q=k.N&&nitro>0&&count<=0?.07:0;cam.position.set(x*.7+(Math.random()-.5)*q,3.6+(Math.random()-.5)*q,8.2);cam.lookAt(x*.85,1.2,-8)}
            else{const a=now/2500;cam.position.set(x+Math.sin(a)*7,2.6,Math.cos(a)*7);cam.lookAt(x,1.6,0)}
            cam.fov=62+v*.18; cam.updateProjectionMatrix();
            if(au){osc.frequency.value=45+(v%22)*4+v;vol.gain.value=run?.07:0}
            $('spd').textContent=v*3.6|0; $('sc').textContent='Tanga: '+money+'  Nitro: '+(nitro|0)+'%  Ochko: '+(score|0);
            ren.render(sc,cam);
          }
          requestAnimationFrame(loop);
          </script></body></html>
          EOF
      - name: APK yig'ish
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: sunnatilla-poygasi
          path: app/build/outputs/apk/debug/app-debug.apk
