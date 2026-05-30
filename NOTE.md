# Label Studio ML Backend 实战笔记

本文整理一次实战中遇到的所有问题与解决方案，按使用流程组织。涉及版本：**Label Studio 1.23.0**。

---

## 1. ML Backend 交互式 bbox 检测的工作原理

### 数据流

```
前端 smart 工具绘制 bbox
    ↓
POST /api/ml/{pk}/interactive-annotating  { task, context }
    ↓
MLBackend.interactive_annotating(task, context)
    ↓
api.make_predictions(tasks, project, context)  →  ML 后端 /predict
    ↓
返回结果 → 前端渲染为新 region
```

### 关键代码

- `label_studio/ml/api.py:353-423` — `MLBackendInteractiveAnnotating` API
- `label_studio/ml/models.py:367-409` — `interactive_annotating` 方法
- `label_studio/ml/api_connector.py:209-226` — 请求构造，`params.context` 携带用户绘制的 bbox

### Payload 示例

请求：
```json
{"task": 123, "context": {"x": 100, "y": 150, "width": 200, "height": 200}}
```

ML 后端响应（`is_interactive=True` 时只取 `results[0]`）：
```json
{
  "results": [{
    "result": [
      {"value": {"x": 120, "y": 160, "width": 180, "height": 190},
       "from_name": "smart_label", "to_name": "image", "type": "rectanglelabels"}
    ],
    "score": 0.95
  }]
}
```

---

## 2. 在网页上设置和使用 ML Backend

### 启动 ML Backend（外部服务）

```bash
git clone https://github.com/HumanSignal/label-studio-ml-backend.git
cd label-studio-ml-backend/label_studio_ml/examples/segment_anything_model
docker-compose up
curl http://localhost:9090   # {"model_class":"SamMLBackend","status":"UP"}
```

Docker 网络注意：LS 在容器里时，URL 用 `http://host.docker.internal:9090` 或宿主机 IP，不能用 `localhost`。

### 在网页连接

**Settings → Model → Connect Model**：

| 字段 | 值 |
|------|------|
| Name | 任意 |
| Backend URL | `http://localhost:9090` |
| Authentication | 通常 No Auth |
| Interactive preannotations | **必须勾选**（手画框触发预测的开关）|

测试连接：Model 卡片右侧 **... → Send Test Request**。

### Labeling Interface 配置

**最简单做法**：在原标签上加 `smart="true"`，会同时显示手动和智能工具：

```xml
<RectangleLabels name="label" toName="image" smart="true">
  <Label value="cat" background="yellow"/>
  <Label value="dog" background="blue"/>
</RectangleLabels>
```

**双块写法**（仅当需要不同 label 集时）：
```xml
<RectangleLabels name="label" toName="image">
  <Label value="cat" background="yellow"/>
</RectangleLabels>
<RectangleLabels name="smart_label" toName="image" smart="true">
  <Label value="object" background="#FF00FF"/>
</RectangleLabels>
```
- 外层 `name` 必须不同
- 内层 `<Label value="">` 可同可不同，**但必须与 ML Backend 返回的 label 字符串一致**

### 在标注页使用

1. 打开任务
2. **底部开 Auto-Annotation 开关**
3. 工具栏会出现**两个矩形图标**（普通 + 智能，是 `altIcon`，不是魔棒）
4. 选智能矩形 → 选标签 → **拖动画框**（单击不触发）
5. 等模型返回 → 接受/拒绝

### 其他常用 UI 入口

- **Send Test Request**：随机抽 task 测后端，弹窗显示完整 req/resp
- **Edit 模型**：Model 卡片菜单 → Edit，改 URL/勾选
- **自动训练闭环**：Model 页底部 **Start model training on annotation submission**
- **批量预测**：Data Manager → 勾选 → Actions → **Retrieve Predictions**
- **自动预标注**：Settings → Annotation → **Use predictions to prelabel tasks**

---

## 3. Smart 工具问题排查

### 现象：点击图片无反应 / 只有一个矩形图标

源码：`web/libs/editor/src/tags/control/Base.js:61-67`
```js
get smartEnabled() {
  const smart = self.smart ?? false;
  const autoAnnotation = getRoot(self)?.autoAnnotation ?? false;
  return (autoAnnotation && smart) || self.smartonly || false;
}
```

四个前置条件**全部满足**才会触发：

1. labeling config 含 `smart="true"`
2. ML Backend 设置里 **Interactive preannotations 已勾选**（决定 `is_interactive` 标记）
3. 标注页底部 **Auto-Annotation 开启**
4. 选中了一个 label

工具栏出现**两个**矩形图标 = smart 模式真正激活。只看到一个紫色框 = 上述某条没满足，**九成是步骤 2 没勾**。

### 现象：必须拖动画框，单击无效

源码：`web/libs/editor/src/regions/RectRegion.jsx:457,488` 在 `onTransformEnd` 和 `onDragEnd` 调用 `notifyDrawingFinished()`，只在完整绘制完成后才发请求。

### 浏览器排查

F12 → Network 找 `interactive-annotating`：
- 无请求 → 前置条件没满足
- 4xx/5xx → 后端报错，看 Response
- 200 但 UI 无变化 → 返回结构不对（`from_name`/label 字符串与 config 不匹配 → 被静默丢弃）

---

## 4. 修改已有 bbox 是否调用 backend

`mixins/Regions.js:102-115` 的 `shouldNotifyDrawingFinished`：
```js
const canBeReasonOfNotification = self.supportSuggestions
  ? self.dynamic && !self.fromSuggestion : true;
const isSmartEnabled = self.results.some((r) => r.from_name.smartEnabled);
return isSmartEnabled && canBeReasonOfNotification;
```

| Region 来源 | `dynamic` | `fromSuggestion` | 移动/缩放重新触发 ML |
|------|------|------|------|
| 普通矩形工具画的 | false | false | ❌ |
| **smart 工具画的种子框** | true | false | ✅ |
| 模型返回并接受的预测 | true | true | ❌ |

用途：拖动原始 smart 框 = 调整 prompt 重新推理；精修预测结果不会循环触发。

---

## 5. 种子框处理：模型要不要返回？

**默认不需要**。`Annotation.js:1388-1412` 的 `acceptAllSuggestions` 接受后会调用 `deleteAllDynamicregions()`，把所有 `dynamic=true` 的 region（即种子框）**全删掉**。

- 种子框 = 临时 prompt，不算最终标注 — 这是 SAM-style 流程的设计
- 想保留种子作为正式标注 → **模型必须把种子也返回**（作为 `fromSuggestion=true` 的一员，不会被清理）
- 想完全不让 ML 触发的种子 → 先用**普通工具**画，再切 smart 工具画 prompt

---

## 6. 多次 smart 触发导致 bbox 重复

### 场景

画 A → 模型返回 A+B → 接受 → 工作区有 A、B → 画 C → 模型返回 A+B+C → 工作区出现 5 个（重复 A、B）。

### 原因

`acceptSuggestion` 只在 result `cleanId` 相同时去重（`Annotation.js:1442-1447`），模型每次返回随机 ID 不起作用。

### 解决：Backend 内 IoU 去重

`label_studio/ml/models.py:374` 的序列化器把 `tasks[0]['drafts']` 一并发给后端，包含当前工作区所有 region。后端据此过滤：

```python
def predict(self, tasks, context, **kwargs):
    task = tasks[0]
    seed = context['result']
    existing = []
    for d in task.get('drafts', []):
        existing.extend(d.get('result', []))

    all_detections = run_detector(image, prompt=seed)
    new = [d for d in all_detections
           if max((iou(d, e['value']) for e in existing
                   if e.get('type') == 'rectanglelabels'), default=0) < 0.5]
    return {"results": [{"result": [box_to_region(d) for d in new]}]}
```

LS 坐标是**图像百分比 0-100**，不是像素。

---

## 7. 跨 Label Studio 实例迁移标注

### 推荐：JSON 导出导入

**源端导出**：
```bash
curl -X GET "http://source-ls:8080/api/projects/{PID}/export?exportType=JSON&download_all_tasks=true" \
  -H "Authorization: Token <SOURCE_KEY>" -o export.json
```

**目标端导入**（如果目标没有任务）：
```bash
curl -X POST "http://target-ls:8080/api/projects/{TPID}/import" \
  -H "Authorization: Token <TARGET_KEY>" -H "Content-Type: application/json" \
  --data @export.json
```

### 目标已有同名 task，按 data.image 路径匹配

```python
SRC = json.load(open('export.json'))
tasks = requests.get(f"{TARGET}/api/projects/{PID}/tasks/?page_size=10000",
                     headers=H).json()
idx = {t['data']['image']: t['id'] for t in tasks}

for src_task in SRC:
    target_id = idx.get(src_task['data']['image'])
    if not target_id: continue
    for ann in src_task.get('annotations', []):
        requests.post(f"{TARGET}/api/tasks/{target_id}/annotations/",
                      headers=H, json={"result": ann['result']})
```

注意：
- labeling config 必须兼容（`from_name`、label `value` 都得在）
- 图片存储后端也得指向相同路径
- `completed_by` 会落到导入者，要保留来源需先在目标建对应 user

### 把别人的结果当 predictions 导入更优雅

POST 到 `/api/predictions/`（**扁平路由**，不是 `/api/tasks/{id}/predictions/`）：
```python
requests.post(f"{API}/api/predictions/", headers=H, json={
    "task": target_task_id,
    "result": [...],
    "model_version": "annotator-2"
})
```

Settings → Annotation 开 **Use predictions to prelabel tasks** → 用户打开 task 自动作为草稿进入工作区。

**但注意**：prelabel 逻辑**仅在 task 还没有任何 annotation 时生效**。已有 annotation → prediction 永远只是只读旁观者。

---

## 8. 合并多 annotator 标注

LS 不会自动合并多份 annotation。如果同一 task 有你和其他人的两份，新画的框只属于当前那份。

### 合并脚本（IoU 去重）

```python
import requests

API = "http://localhost:8080"
H = {"Authorization": f"Bearer {ACCESS}"}   # 见第 10 节
PROJECT_ID = 1
IOU_THRESHOLD = 0.5

def iou(a, b):
    ax2, ay2 = a["x"] + a["width"], a["y"] + a["height"]
    bx2, by2 = b["x"] + b["width"], b["y"] + b["height"]
    ix1, iy1 = max(a["x"], b["x"]), max(a["y"], b["y"])
    ix2, iy2 = min(ax2, bx2), min(ay2, by2)
    iw, ih = max(0, ix2 - ix1), max(0, iy2 - iy1)
    inter = iw * ih
    union = a["width"]*a["height"] + b["width"]*b["height"] - inter
    return inter / union if union > 0 else 0

def same_label(r1, r2):
    return set(r1["value"].get("rectanglelabels", [])) == \
           set(r2["value"].get("rectanglelabels", []))

def merge_results(*result_lists):
    merged = []
    for results in result_lists:
        for r in results:
            if r.get("type") != "rectanglelabels":
                merged.append(r); continue
            dup = next((m for m in merged
                        if m.get("type") == "rectanglelabels"
                        and same_label(m, r)
                        and iou(m["value"], r["value"]) > IOU_THRESHOLD), None)
            if not dup:
                merged.append(r)
    return merged

tasks = requests.get(f"{API}/api/projects/{PROJECT_ID}/tasks/?page_size=10000",
                     headers=H).json()
for t in tasks:
    anns = requests.get(f"{API}/api/tasks/{t['id']}/annotations/",
                        headers=H).json()
    if len(anns) < 2: continue
    merged = merge_results(*(a["result"] for a in anns))
    # dry-run 看一下再删旧的
    requests.post(f"{API}/api/tasks/{t['id']}/annotations/",
                  headers=H, json={"result": merged})
    # for a in anns:
    #     requests.delete(f"{API}/api/annotations/{a['id']}/", headers=H)
```

### API 路径与字段确认

| 操作 | 路径 |
|------|------|
| 列任务 | `GET /api/projects/{id}/tasks/?page_size=N` 返回扁平 list |
| 列 task 的 annotations | `GET /api/tasks/{id}/annotations/` |
| 新建 annotation | `POST /api/tasks/{id}/annotations/` |
| 删 annotation | `DELETE /api/annotations/{id}/` |
| 创建 prediction | `POST /api/predictions/` body 带 `task` |

### `ground_truth` 字段

`tasks/models.py:713-717` 定义，默认 False。POST 时显式写 `"ground_truth": False` 是冗余可省。

**注意**：`tasks/api.py:850-851` 的 `ensure_unique_groundtruth` 保证一个 task 最多一份 GT，设新 GT 会自动清掉同 task 旧的。

### 训练时是否过滤 GT

`label_studio/ml/api_connector.py:184-207` 的 `train()`：
```python
tasks = project.tasks.annotate(num_annotations=Count('annotations')).filter(num_annotations__gt=0)
```
**LS 服务端不按 GT 过滤**，把所有有 annotation 的 task 全发给 backend。`use_ground_truth` 参数仅透传，是否过滤由你的 ML Backend 自己决定。

UI 也**没有"一键全设 GT"批量操作**（Data Manager basic actions 只有 Retrieve Predictions、Delete Tasks/Annotations/Predictions）。多 annotation/task 时"全设" 在逻辑上不可能（一 task 一 GT 的约束）。

**结论**：多数场景留默认 False，直接 Start Training 即可。

---

## 9. 在已有 annotation 的 task 上 POST prediction 会发生什么

场景：task 278 已有用户 annotation；Settings 选了 SAM3 作为 prelabel model；POST 一份新 prediction（model_version=`annotator-2`）。

刷新后：
- **主画布仍显示你的 annotation 不变**
- Predictions 面板多一行 `annotator-2`，**只读**
- Predictions 下拉框多一个可选项
- prelabel 逻辑被跳过（已有 annotation）
- 你设置选的是 SAM3，新 prediction model_version 不匹配，**本来也轮不到它**

想真正合入只能：
1. 删现有 annotation 后让 prediction 触发 prelabel
2. UI 点 "Create Annotation from Prediction"
3. **直接 PATCH 你 annotation 的 result**（最实用）

---

## 10. API 认证（401 排查全过程）

### Label Studio 1.23 有两套 token

| 类型 | UI 位置 | 格式 | Header |
|------|------|------|------|
| Legacy Token | "Access Token" 区域 | 单段字符串 | `Authorization: Token <key>` |
| **Personal Access Token (PAT)** | "Personal Access Token" 区域 | **JWT，三段点分隔** | `Authorization: Bearer <access-jwt>` |

不同实例可能只启用其中一种（org 的 `legacy_api_tokens_enabled` / `api_tokens_enabled` 控制）。

### PAT 其实是 **refresh token**

`label_studio/jwt_auth/models.py:74` —— `LSAPIToken(RefreshToken)`。

页面 Copy 给你的 JWT 解码后是：
```json
{"token_type":"refresh", "exp":..., "user_id":"1"}
```

**不能直接拿来认证**，会被 DRF TokenAuth 当字符串去 token 表查 → "Invalid token"，或被 JWT 中间件拒绝（只认 access 类型）→ "credentials not provided"。

### 正确流程：refresh → access → API

```python
import requests

API = "http://localhost:8080"
REFRESH = "eyJhbGciOi...你的整段refresh..."

# 1. 换 access
r = requests.post(f"{API}/api/token/refresh/", json={"refresh": REFRESH})
assert r.status_code == 200, r.text
ACCESS = r.json()["access"]

H = {"Authorization": f"Bearer {ACCESS}"}

# 2. 后续 API 调用都用 H
r = requests.get(f"{API}/api/projects/", headers=H)
print(r.status_code, len(r.json().get("results", r.json())))
```

### 验证 token 的最小命令

```bash
TOKEN='复制粘贴这里'
echo "len=${#TOKEN}"   # legacy ≈40，JWT ≈200+
curl -i -H "Authorization: Token ${TOKEN}" http://localhost:8080/api/projects/   # legacy
# 或
curl -i -H "Authorization: Bearer ${TOKEN}" http://localhost:8080/api/projects/   # JWT access
```

### 常见 401 原因

| 错误信息 | 原因 |
|------|------|
| `Invalid token` | DRF TokenAuth 查不到字符串：要么用了 JWT/PAT 当 Token、要么字符串带空格/截断、要么实例不对 |
| `Authentication credentials were not provided` | Bearer 头但 JWT 中间件没接受：refresh 类型当 access 用、token 过期、特性标志关闭 |
| `Authentication token no longer valid: legacy ... disabled` | 组织关掉了 legacy token，必须用 PAT + Bearer |

### 注意

- **access token 有有效期**（短），refresh 长期。脚本启动时 refresh 一次拿新 access 即可
- `/api/projects/` 返回 `{"count", "next", "previous", "results":[...]}` 分页结构
- `/api/projects/{id}/tasks/?page_size=N` 返回**扁平 list**

---

## 附录：完整 Python 工具脚本骨架

```python
import requests

API = "http://localhost:8080"
REFRESH = "<你的PAT refresh JWT>"

def get_headers():
    r = requests.post(f"{API}/api/token/refresh/", json={"refresh": REFRESH})
    r.raise_for_status()
    return {"Authorization": f"Bearer {r.json()['access']}"}

H = get_headers()

# 列项目
print(requests.get(f"{API}/api/projects/", headers=H).json())

# 列项目 N 下所有 task（扁平 list）
tasks = requests.get(f"{API}/api/projects/1/tasks/?page_size=10000", headers=H).json()
print(f"{len(tasks)} tasks")
if len(tasks) == 10000:
    print("WARNING 可能被截断，需要分页循环")

# 列 task 的 annotations
anns = requests.get(f"{API}/api/tasks/278/annotations/", headers=H).json()

# 修改 annotation 的 result（merge 等）
requests.patch(f"{API}/api/annotations/{ann_id}/",
               headers=H, json={"result": merged_result})

# 创建 annotation
requests.post(f"{API}/api/tasks/278/annotations/",
              headers=H, json={"result": [...]})

# 创建 prediction
requests.post(f"{API}/api/predictions/", headers=H,
              json={"task": 278, "result": [...], "model_version": "v1"})

# 删除 annotation
requests.delete(f"{API}/api/annotations/{ann_id}/", headers=H)
```
