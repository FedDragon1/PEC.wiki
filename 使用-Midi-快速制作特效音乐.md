# 概述
## 有哪些功能？
在 `pec.util` 包内，有两个与 Midi 相关的工具，和一个用于整合文件的小帮手

`MidiOut.java` 帮助从 Midi 文件读取音高与时间，自动生成所有用于地图的方块，或是导出为 Excel 进行精修后利用 `MidiIn.java` 生成最终的文件

`MidiIn.java` 可以读取 Excel 然后根据文件的内容自动生成 `.mcunction` 文件

`FileCombiner.java` 可以将所有在同时触发的 `.mcfunction` 文件用另一个文件调用，并将玩家向前传送一格

## 为什么要用 Excel?
由于在制作特效音乐的时候，通常会根据音乐的结构使用多种不同的线与消失特效

通过 Excel, 可以对每一条线进行精修，达到想要的效果，而重复的部分也可以直接拖拽拓展

总的来说，要修改每条代码的一部分，所以单元格肯定是最佳选择 (￣_,￣ )

---

# Midi Out
## 构造器与生成对象
```
1. MidiOut mo1 = new MidiOut(String OUT_PATH, String MIDI_PATH, int BASE);
2. MidiOut mo2 = new MidiOut(String OUT_PATH, String MIDI_PATH);
3. MidiOut mo3 = new MidiOut(String MIDI_PATH, int BASE);
4. MidiOut mo4 = new MidiOut(String MIDI_PATH);
```
OUT_PATH：文件输出路径，如果不指定默认为文件所在文件夹 <br>
MIDI_PATH：Midi 文件的路径 <br>
BASE：16 分音符对应的长度，比如 3 就是每 16 分音符在 x 轴上持续 3 格

## 方法
1. `blocks(String... blocks)` <br>
   将 Midi 文件的音符转换成 Minecraft 的方块 <br>
   blocks：每一轨使用的方块
2. `lines()` <br>
   将 Midi 文件转换成 Excel 文件，用于精修线条样式 <br>
   下面是生成的 Excel 的例子：

| \ | A | B | C | D | E | F | G | H |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 |PEN|.draw("|KEY| ", | 0 | , 200, 0, 84, 200, 9, " | PARTICLE | "); |
| 2 |PEN|.draw("|KEY| ", | 84 | , 200, 9, 85, 200, 11, " | PARTICLE | "); |

3. `disappear()` <br>
   将 Midi 文件转换成 Excel 文件，用于精修消失特效 <br>
   下面是生成的 Excel 的例子：

| \ | A | B | C | D | E | F | G | H |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 |PEN|.draw(84, 200, 9, "|EFFECT| ", | PER SIDE PARTICLE | ," | PARTICLE | "); |
| 2 |PEN|.draw(85, 200, 11, "|EFFECT| ", | PER SIDE PARTICLE | ," | PARTICLE | "); |

---

# Midi In
## 构造器与生成对象
```
MidiIn mi = new MidiIn(String outPath, String... customizations);
```
outPath：文件输出路径，如果不指定默认为文件所在文件夹；需要四倍反斜线，比如 `C:\\\\Users\\\\......`<br>
customizations： 由于是系统生成，所以当需要使用 `save` 过的样式时需要添加，比如：
```
MidiIn mi = new MidiIn(PATH,
"p.save(\"hs\", true, \"t+((y2-y1)/(x2-x1))((2t^2)/(x2-x1)-2t)\", \"(t*(y2-y1)-2t^2)/(x2-x1)+2t\", \"(z2-z1)/(x2-x1)t\", \"hs\", 2);", 
"p.save(\"vs\", true, \"t\", \"(y2-y1)/(x2-x1)t\", \"(z2-z1)/(x2-x1)t\", \"vs\", 2);");
```
## 方法
1. `rewriteAddons(String... customizations)`<br>
   重写自定义参数，比如转换完线条 Excel 后转换消失特效的 Excel，就需要把线条自定义替换成消失特效的<br>
   customizations：重写的自定义样式
2. `addAddons(String... customizations)`<br>
   和上一个唯一不一样的就是追加而非替换
3. `cast(String ExcelPath)`<br>
   读取 `.xlsx` 文件并转换成 `.mcfunction` 文件<br>
   ExcelPath：工作簿的路径

---

# File Combiner
## 方法
- `combine(int end, String path)`<br>
静态方法，给定 x 坐标最大值和文件路径来整合文件
