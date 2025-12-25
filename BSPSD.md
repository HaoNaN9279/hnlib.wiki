# BSPSD

用于在做好绑定的骨骼模型上生成基于[Pose Space Deformation算法](https://en.wikipedia.org/wiki/Pose_space_deformation)的Driver，使得能够生成基于骨骼移动旋转的自动Shape Key混合效果。  
（卡在哪儿了？需要获取在应用完所有约束计算后的骨骼的matrix,但是在Driver的Scripted Expression中尝试调用Python脚本中的函数时会卡死。）

## 工作原理：
给做好骨骼绑定的mesh注册选定的shape key与在pose mode下有变化的骨骼的对应关系，存储为blend文件内的json文件，
然后生成driver使用的python函数的脚本。这两个文件有且只有一份，json文件中的内容会更新。然后在armature上创建自定义的float property，一个shape key对应一个。并添加driver通过调用python脚本中的函数，计算该shape key的value值。再在shape key的value值上添加driver，直接引用前面创建好的property的值。（shape key的driver如果直接计算，该driver不会实时更新）  

## 使用方法：
1. 准备好做好绑定的模型；
2. 在pose mode下调整姿势；
3. 在object mode下创建一个shape key，命名前缀必须为“BSPSD_”，将value设置为1，启用编辑；
4. 在edit mode或者sculpt mode下编辑当前姿势下的shape key；
5. 编辑完成后，确保当前shape key被选择，点击Regist按钮注册，然后关闭shape key编辑；
6. 如果需要调整当前shape key对应的姿势，先调整好新姿势，重新点击regist按钮即可；
7. 点击unregist删除当前选定的shape key的数据