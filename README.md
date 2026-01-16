# ChArUco手眼标定系统

这是一个完整的ChArUco标定板检测和手眼标定系统，用于机器人视觉应用。

## 功能特点

- 高精度ChArUco角点检测
- 位姿估计（相机到标定板的变换）
- 输出标准化的位姿参数：[δx, δy, δz, γ, α, β]
  - 平移单位：米（m）
  - 旋转单位：弧度（rad）
  - 旋转顺序：Z-Y-X（绕Z轴→绕Y轴→绕X轴）
- 重投影误差计算
- 可视化检测结果

## 项目结构

```
charuco_calibration/
├── config/
│   ├── camera_info.yaml          # 相机内参配置
│   └── charuco_config.yaml       # ChArUco板配置
├── data/                          # 输入图片目录
├── outputs/                       # 输出结果目录
│   ├── detected/                  # 检测结果图片
│   └── poses.txt                  # 位姿变换结果
├── src/
│   ├── charuco_detector.py       # ChArUco检测核心代码
│   ├── pose_estimator.py         # 位姿估计
│   └── utils.py                   # 工具函数
├── main.py                        # 主程序入口
├── requirements.txt               # 依赖包
└── README.md                      # 本文件
```

## 安装依赖

```bash
pip install -r requirements.txt
```

主要依赖：
- opencv-contrib-python >= 4.8.0
- numpy >= 1.24.0
- PyYAML >= 6.0
- scipy >= 1.10.0

## 配置说明

### 1. 相机内参配置 (config/camera_info.yaml)

根据你的相机标定结果修改以下参数：

```yaml
camera_matrix:
  fx: 1000.0  # 焦距x
  fy: 1000.0  # 焦距y
  cx: 640.0   # 主点x
  cy: 360.0   # 主点y

distortion_coefficients:
  k1: 0.0  # 径向畸变系数
  k2: 0.0
  p1: 0.0  # 切向畸变系数
  p2: 0.0
  k3: 0.0

image_size:
  width: 1280
  height: 720
```

### 2. ChArUco板配置 (config/charuco_config.yaml)

根据你打印的ChArUco板实际尺寸修改：

```yaml
charuco_board:
  squares_x: 16        # 水平方向方块数
  squares_y: 16        # 垂直方向方块数
  square_length: 0.04  # 方块边长（米）
  marker_length: 0.03  # ArUco标记边长（米）
  dictionary: DICT_6X6_250  # ArUco字典类型
```

**重要提示**：
- `square_length`和`marker_length`必须使用实际测量值（单位：米）
- 测量时使用高精度工具（如游标卡尺）
- 确保打印时没有缩放

### 3. 检测参数调优（可选）

在`charuco_config.yaml`中可以调整检测参数：

```yaml
detection:
  adaptive_thresh_win_size_min: 3
  adaptive_thresh_win_size_max: 23
  corner_refinement_method: NONE  # 建议保持NONE
  min_marker_perimeter_rate: 0.03
  max_marker_perimeter_rate: 4.0
```

## 使用方法

### 1. 准备图像

将ChArUco标定板的图像放入`data/`目录：

```bash
data/
├── image_001.jpg
├── image_002.jpg
├── image_003.jpg
└── ...
```

支持的图像格式：`.jpg`, `.jpeg`, `.png`, `.bmp`

### 2. 运行标定

```bash
python main.py
```

### 3. 查看结果

程序会在`outputs/`目录生成：

- `detected/` - 带检测结果标注的图像
  - 绿色圆点：检测到的ChArUco角点
  - 彩色坐标轴：估计的标定板坐标系
  - 文本信息：位姿变换参数
  
- `poses.txt` - 位姿变换结果文本文件

### 4. 结果格式

`poses.txt`文件格式：

```
image_name dx dy dz gamma alpha beta reprojection_error num_corners
```

示例：
```
image_001.jpg 0.12345678 -0.05432109 0.45678901 0.12345678 -0.03456789 0.01234567 0.3456 48
```

参数说明：
- `dx, dy, dz`：平移向量（米）
- `gamma`：绕Z轴旋转角度（弧度）
- `alpha`：绕Y轴旋转角度（弧度）
- `beta`：绕X轴旋转角度（弧度）
- `reprojection_error`：重投影误差（像素）
- `num_corners`：检测到的角点数量

## 坐标系说明

### 相机坐标系
- X轴：指向右侧
- Y轴：指向下方
- Z轴：指向前方（光轴方向）

### 标定板坐标系
- 原点：板的左下角
- X轴：水平向右
- Y轴：垂直向上
- Z轴：垂直板面向外

### 位姿变换
输出的位姿参数表示：**相机坐标系 → 标定板坐标系** 的变换

变换顺序：
1. 平移：(δx, δy, δz)
2. 旋转：先绕Z轴旋转γ → 再绕Y轴旋转α → 最后绕X轴旋转β

## 最佳实践

### 1. 图像采集建议

- **照明**：均匀光照，避免强烈阴影和反光
- **焦距**：标定板占据图像的40%-70%
- **角度**：采集不同角度和位置的图像（建议15-30张）
- **清晰度**：确保标记清晰，无运动模糊
- **覆盖范围**：覆盖机器人工作空间的不同位置

### 2. 标定板制作

- **打印**：使用高质量打印机，确保无缩放
- **材料**：粘贴到硬质平整材料上（如亚克力板）
- **测量**：打印后实际测量方块尺寸，更新配置文件

### 3. 质量检查

- 检查`reprojection_error`：应小于1.0像素
- 检查检测到的角点数量：应该稳定且足够多（>30个）
- 查看可视化结果：坐标轴方向应合理

### 4. 常见问题

**问题1：检测不到标记**
- 解决：增加光照、提高图像质量、调整`min_marker_perimeter_rate`

**问题2：角点数量少**
- 解决：让标定板更靠近相机、提高图像分辨率

**问题3：重投影误差大**
- 解决：重新标定相机内参、确保标定板平整、提高图像质量

**问题4：位姿估计失败**
- 解决：确保检测到足够多的角点（至少4个）、检查相机参数是否正确

## 进阶功能

### 自定义处理流程

可以修改`main.py`来定制处理流程：

```python
# 只处理特定图像
image_files = [Path('data/image_001.jpg'), Path('data/image_002.jpg')]

# 调整可视化参数
img_with_axis = pose_estimator.draw_axis(
    img_detected, rvec, tvec, camera_matrix, dist_coeffs,
    length=0.1  # 坐标轴长度
)

# 添加额外的验证
is_valid, message = pose_estimator.verify_pose(rvec, tvec)
```

### 批量处理

对于大量图像，可以使用多进程加速：

```python
from multiprocessing import Pool

def process_single_image(image_path):
    # 处理单张图像
    pass

with Pool(4) as p:
    p.map(process_single_image, image_files)
```

## 输出数据使用

位姿数据可以直接用于：
- 手眼标定（Eye-in-Hand或Eye-to-Hand）
- 机器人坐标系标定
- 视觉引导抓取
- 3D重建

## 参考资料

- [OpenCV ArUco文档](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html)
- [ChArUco标定](https://docs.opencv.org/4.x/df/d4a/tutorial_charuco_detection.html)
- [手眼标定理论](https://en.wikipedia.org/wiki/Hand_eye_calibration_problem)

## 许可证

MIT License

## 联系方式

如有问题或建议，欢迎提Issue。