---
name: "Creative Log · Ink / Paper / Acid"
version: "1.1"
style_prompt_short: >
  以米白创作画布、黑色操作栏和荧光绿建立鲜明的创意工具界面。
  大写实心／镂空字排负责开场，清楚的文字、关系线与选中状态贯穿实际操作。
style_prompt_full: >
  Preserve Creative Log's Syne wordmark and acid-green identity. Use warm paper #F2EADB
  for the entire creative workspace, including the opening poster, relationship graph,
  list view and workspace toolbar. Use ink #0D0C09 and near-black #11100D for the
  header and operating rail, with acid #C2ED30 reserved for identity, primary actions,
  selected text and opportunity nodes. The opening is a real typographic composition:
  A WORLD / STARTS WITH / A WORD., in Syne 800: WORLD is smaller and outlined,
  WORD is the largest solid form. Keep sentence reading order and use three horizontal
  instructional columns below, without cards. Change composition by container
  size rather than shrinking every element. Continue the same system through the app:
  paper-and-ink nodes, warm amber extensions, acid-green opportunities, black selected
  circles with acid text, legible warm-grey connectors and darker highlighted ancestry.
  Lists are editorial rows with distinct titles, field labels and source metadata.
  The operating rail remains calm and precise: visible scrollable prompts, small copy
  controls, a fixed current-step heading and a single bottom update or next action.
  START uses the same Syne 800 face as the wordmark at 13px in a compact 40px-high
  frame. The header carries a quiet Chinese author signature at the far right, not a help
  button. Hide empty graph tools until a starting word is committed. Use Noto Sans SC for
  Chinese reading, measured spacing, square two-pixel corners, complete borders and
  no decorative shadows or continuous animation. Preserve keyboard focus, readable
  contrast, plain Chinese instructions and all established interaction behavior.
colors:
  primary:
    - name: "Ink"
      hex: "#0D0C09"
      role: "品牌底色、创作画布正文、已选联想"
    - name: "Paper"
      hex: "#F2EADB"
      role: "首页、图谱、列表、画布工具栏的持续工作底色"
  accent:
    - name: "Acid"
      hex: "#C2ED30"
      role: "品牌、START、主要操作、机会节点、已选联想文字"
  supporting:
    - name: "Paper connector"
      hex: "#807767"
      role: "关系连线，实色避免线条在米白底上消失"
    - name: "Extension"
      hex: "#E8DDC8"
      role: "第二轮联想填充，与三轮图例保持同色系"
    - name: "Paper green"
      hex: "#52650E"
      role: "米白底上的绿色图例、待验证标签和高亮来源线"
    - name: "Paper metadata"
      hex: "#6B6458"
      role: "浅底上的说明、字段名和来源信息"
typography:
  display: "Syne 800；WORLD 为小型镂空辅助，WORD 为 32–96px 实心主角；START 13px"
  reading: "Noto Sans SC 14–15px，中文行高 1.8–1.95"
  labels: "Noto Sans SC 12–13px，保持词组、短标签和数字单位完整"
  metadata: "Space Grotesk 用于编号及数值，不承担品牌标题"
layout:
  desktop: "米白创作画布 + 默认 400px 黑色操作栏；操作栏可调宽"
  current_step: "固定在栏顶；阶段与词语上下分组；上一步和更换词语为小文字入口"
  action: "底部按阶段显示生成第一层·直觉闪现、生成第二层·继续延伸、生成第三层·发现机会；已有结果改用更新，参照阶段显示生成/更新参照列表；待回复非空只显示本次生成动作"
  list: "轮次标题停驻于滚动区上沿，行标题与定位留有避让距离；字段标签与正文对齐"
  opening: "桌面三栏说明；小屏仍保持清楚的横向三步，作者署名不单独掉行"
  small_screen: "画布与操作栏上下排，字排按容器重排；提示词与正文不因首页风格而缩小"
motion:
  selection: "选中填色与文字同步切换，不做造成低对比中间态的填色过渡"
  focus: "只强调真实来源；不添加持续呼吸、漂浮和无意义入场效果"
---

## 成品判断

- 检查首页、每轮图谱、列表、联想详情、参照卡片、错误和空状态，不能只验首页。
- 图谱中的连线来自实际来源记录；视觉样式不能暗示未记录的逻辑关系。
- 首页可有表现力，操作中的阅读尺寸和稳定入口必须保住。
- 选中联想应立即成为黑底荧光字，任何过渡帧也不能出现绿底绿字。
- 在真实宽度、字体加载与回退状态下检查字形、裁切、断行及按钮文字。

- 长图谱标题按圆形边界缩短显示，三行最多各五字并在末尾省略；详情保留全文。
- 更换词语仅由 START 提交；上一步/下一步不提交词语草稿。回复草稿只在当前页面会话内暂留，不写本地存储。
