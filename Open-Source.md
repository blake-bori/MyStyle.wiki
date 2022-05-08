# Front-End

## HTTP communication (axios, asynchronous function)
**Usgin axios for HTTP communication**

```javascript
const instance = axios.create({
    baseURL: "http://mystyle-server.shop"
});
```

```javascript
export async function axiosFunc(url, parameter) {
    return http.get(url+ parameter);
    return http.patch(url+ parameter);
    return http.post(url+ parameter);
}
```

> `url`: Additional url after baseURL in http module

> `parameter`: Data to be sent to that url(server)

---------------------------------------

**vue.js as asynchronous function**

```javascript
func(context, data) {
    console.log("action - func 실행");
    apiModule
        .axiosFunc(data)
        .then((response) => {
            if (response.data.isSuccess) {
                console.log("결과 : " + response.data.message);
                console.log("코드 : " + response.data.code);

                context.commit("responseFunc", response.data.result);
            } else {
                console.log("결과 : " + response.data.message);
                console.log("코드 : " + response.data.code);
            }
        })
        // 에러 발생 시 (예: 서버 닫힘)
        .catch((error) => {
            console.log("에러 : " + error);
        });
},
```

```javascript
this.$store.dispatch("func", data);
```

> `Data`: Data to be sent to the server

> `apiModule.axiosFunc(data)`: Use axios to call “axiosFunc” and send data

> `context.commit("responseFunc", response.data.result)`: Responses received from server send data of response while calling “responsFunc”

--------------

## makehuman-js

**main.js using makehuman-js**
```javascript
App.prototype.init = function init() {
        self = this;

        this.container = document.getElementById("body_model_canvas");
        if (!this.container) this.container = document.body;

        // setting
        // scene
        // LIGHTS
        // CAMERA
        // RENDERER
        // mouse controls

        // 사람 오브젝트 (중요!)
        this.human = new makehuman.Human(this.resources);
        self.scene.add(self.human);

        // 사람 오브젝트에 기본 신체 사이즈 적용 (default값 적용)
        return new Promise(function(resolve, reject) {
            resolve();
        })
            .then(function() {
                // 사람 모델 생성
                return self.human.loadModel();
            })
            .then(function() {
                self.setHumanDefaults();

                // 신체 사이즈 조절할 수 있는 gui창 생성
                self.gui = new GUI(self);

                // load targets last as it's slow
                // (it loads a ~150mb bin files with targets)
                self.human.loadTargets(`${self.resources.baseUrl}targets/${self.resources.targets}`).then(() => {
                    // 슬라이더 바의 초기값 설정
                    self.setModifierDefaults();

                    // load url encoded attributes, this lets us share humans
                    self.human.io.fromUrl();
                });
            });
    };
```

```javascript
App.prototype.setHumanDefaults = function() {
    // 기본 포즈 설정
    this.human.setPose("standing02");

    // 기본 옷, 눈썹, 헤어스타일, 피부색, 눈 적용
    this.human.proxies.toggleProxy("female_casualsuit01", true);
    this.human.proxies.toggleProxy("eyebrow010", true);
    this.human.proxies.toggleProxy("ponytail01", true);
    this.human.setSkin("young_asian_female/young_asian_female.json");
    this.human.proxies.toggleProxy("Low-Poly", true);

    this.human.mesh.material.materials[0].color = new THREE.Color(R, G, B);
};
```

```javascript
App.prototype.setModifierDefaults = function() {
    // gender, proportion, height값 기본값 적용
    this.human.modifiers.children["macrodetails/Gender"].setValue(0);
    this.human.modifiers.children["macrodetails-proportions/BodyProportions"].setValue(0.5);
    this.human.modifiers.children["macrodetails-height/Height"].setValue(0.5);
};
```

```javascript
App.prototype.sendModel = function() {
    var file=new Blob([self.human.io.toObj()], { type: "text/plain;charset=utf-8" });
}
```

**use**

```javascript
var loadUrls = {
    modeling_sliders: "js/makehuman-data/src/json/sliders/modeling_sliders.json",
    resources: "js/makehuman-data/public/data/resources.json",
};


// 불러온 신체 수치 데이터들을 mapping 시킴
var loader = new THREE.XHRLoader();
Promise.all(_.values(loadUrls).map((url) => new Promise((resolve, reject) => loader.load(url, (data) => 
    resolve(JSON.parse(data))))))
    .then((data) => {
        var keys = Object.keys(loadUrls);
        for (var i = 0; i < keys.length; i++) {
            var key = keys[i];
            window[key] = data[i];
        }
    })
    .then(() => {
        // 모델 띄우는 화면 렌더
        resources.baseUrl = "js/makehuman-data/public/data/";
        this.app = new App(resources, modeling_sliders);
        this.app.init();
        this.app.animate();
    });
```

reference: [makehuman-js](https://github.com/makehuman-js/makehuman-js)

## 3d-model-viewer
Open source rendering 3d models such as obj, gltf, and fbx in vue.js environment<br>
reference: [vue-3d-model](https://github.com/hujiulong/vue-3d-model)

## HTML template 
Web page based on the open source template of colorlib<br>
reference: [colorlib](https://colorlib.com)

# Back-End

## Python script for 3d modeling
```python
import bpy
import sys
# Result of dressing up model with requested top and bottom 

# Delete every object in scene
bpy.ops.object.select_all(action="SELECT")
bpy.ops.object.delete()

# Human File location, Top File location, Bottom File location, Result File location, height
humanFilePath=sys.argv[1]
topFilePath=sys.argv[2]
bottomFilePath=sys.argv[3]
resultPath=sys.argv[4]
height=float(sys.argv[5])

#####################
#### human model ####
#####################
bpy.ops.import_scene.obj(filepath=humanFilePath)

selectedHuman=bpy.data.objects[0]
selectedHuman.select_set(True)
bpy.context.view_layer.objects.active = selectedHuman
bpy.ops.object.modifier_add(type="COLLISION")

##########################
#### cloth(top) model ####
##########################
bpy.ops.import_scene.obj(filepath=topFilePath)

selectedTop=bpy.data.objects[1]
selectedTop.location.z+=height/10-1
selectedTop.select_set(True)
bpy.context.view_layer.objects.active = selectedTop
bpy.ops.object.modifier_add(type="CLOTH")

selectedTop.modifiers["Cloth"].settings.quality=3
selectedTop.modifiers["Cloth"].settings.use_sewing_springs=True
selectedTop.modifiers["Cloth"].settings.sewing_force_max=15
selectedTop.modifiers["Cloth"].collision_settings.use_self_collision=True

#############################
#### cloth(bottom) model ####
#############################
bpy.ops.import_scene.obj(filepath=bottomFilePath)

selectedBottom=bpy.data.objects[1]
selectedBottom.location.z+=height/10*0.5+1
selectedBottom.select_set(True)
bpy.context.view_layer.objects.active = selectedBottom
bpy.ops.object.modifier_add(type="CLOTH")

selectedBottom.modifiers["Cloth"].settings.quality=5
selectedBottom.modifiers["Cloth"].settings.use_sewing_springs=True
selectedBottom.modifiers["Cloth"].settings.sewing_force_max=16
selectedBottom.modifiers["Cloth"].collision_settings.use_self_collision=True

##########################
#### rendering result ####
##########################
for i in range(1,61):
    bpy.context.scene.frame_set(i)

selectedHuman.select_set(True)
bpy.context.view_layer.objects.active = selectedHuman
bpy.ops.object.modifier_apply(modifier="Collision")

selectedTop.select_set(True)
bpy.context.view_layer.objects.active = selectedTop
bpy.ops.object.modifier_apply(modifier="Cloth")

selectedBottom.select_set(True)
bpy.context.view_layer.objects.active = selectedBottom
bpy.ops.object.modifier_apply(modifier="Cloth")

bpy.ops.export_scene.gltf(filepath=resultPath)
```

## Python Shell to implement python file

```javascript
const { PythonShell } = require("python-shell");

var python = require('python-shell');
 // Options to execute python shell
    var options = {
        mode: 'text',
        scriptPath: '',
        args: [filename, topFile, bottomFile, resultLocation,175]
    };
 // Execute python file
    PythonShell.run('modeling.py', options, function (err, results) {
        if (err) {
            console.log(err)
            throw err;
        }
        console.log(results);

```

## Upload File to S3 server

```javascript
const AWS = require('aws-sdk');

 // Parameters to upload to S3
   const s3 = new AWS.S3({
         accessKeyId: accessid,
         secretAccessKey: secretkey,
         region: 'ap-northeast-2',
              Bucket: bucketName
         });

         const params = {
              Bucket: 'bucketName',
              Key: resultLocation,
              Body: data
          };
 // Upload File to S3
         s3.upload(params, async function(err, data) {
              if (err) {
                 //throw err;
                 console.log('error')
                 console.log(err)
               } else {
                  console.log(`File uploaded successfully.`);
                  console.log(data.Location)
                 
               }
         });
```