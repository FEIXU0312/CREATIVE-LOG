---
name: "Creative Log · Ink / Paper / Acid"
version: "1.4"
style_prompt_short: >
  以米白创作画布、黑色操作栏和荧光绿建立鲜明的创意工具界面。
  大写实心／镂空字排负责开场，清楚的文字、关系线与选中状态贯穿实际操作。
style_prompt_full: >
  Preserve Creative Log's Syne wordmark and acid-green identity. Use warm paper #F2EADB
  for the entire creative workspace, including the opening poster, relationship graph,
  list view and workspace toolbar. Use ink #0D0C09 and near-black #11100D for the
  header and operating rail, with acid #C2ED30 reserved for identity, primary actions,
  selected text and opportunity nodes. The opening is a real typographic composition:
  A WORLD / STARTS WITH / A WORD.: A WORLD in solid Syne 800, STARTS WITH as small
  letter-spaced Space Grotesk with a hairline, A WORD. as the largest solid form close
  to full canvas width. The acid round full stop is the seed and the source of the one path line: a fine drafting-sheet orbit with
  the working map's three-ring geometry grows from it, cropped by the canvas edges.
  No outlined text-stroke type. Keep sentence reading order. Below it, show three
  tasks that exactly match the sidebar tabs: Generate Map, Choose Clues, Creative
  Exploration. Nest Input a Word / Give to AI / Paste the Reply under Generate Map
  only, in regular weight, with the three-round note directly after Paste the Reply;
  connect these short phrases with compact content-width arrows, never equal-width
  empty space. On narrow containers the Generate Map section spans the first row and
  the other two tasks share the second. Use no cards. Change composition by container
  size rather than shrinking every element. Continue the same system through the app:
  paper-and-ink nodes, warm amber extensions, acid-green opportunities, black selected
  circles with acid text, legible warm-grey connectors and darker highlighted ancestry.
  Lists are editorial rows with distinct titles, field labels and source metadata.
  The operating rail remains calm and precise: visible scrollable prompts, small copy
  controls, a fixed current-step heading and a single bottom update or next action.
  START uses the same Syne 800 face as the wordmark in a compact 40px-high frame.
  Match its outer width to the measured author-signature width and align their right
  edges; scale the lettering slightly with that width. The header carries a quiet Chinese author signature at the far right, not a help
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
  display: "Syne 800；A WORLD 实心 26–60px，A WORD. 实心 46–150px（约12cqi）；不用 text-stroke 镂空字（Syne 轮廓重叠会露出交叉线）；START 与署名等宽框内适配字号"
  reading: "Noto Sans SC 14px，正文与编辑内容行高约1.8–1.85，保留正常阅读尺寸"
  labels: "问题与字段14px/500较亮；主题24px/700、阶段20px/700、重复条目16px/700；功能提示12px，编号与年份11px"
  placeholders: "全部12px/400，灰色#969083；与问题14px/500形成明确主次。示例用全角例如：，列举用顿号，末尾不加句号"
  context_copy: "四个背景字段统一自然问句；全部可选。展开标题用独立12px SVG箭头，与标题间隔8px；（可选）单独同Noto字体全角标注12px。问题与输入间8px，字段间20px；输入40px高，多行背景框96px起"
  metadata: "Space Grotesk 用于编号及数值，不承担品牌标题"
layout:
  desktop: "米白创作画布 + 默认 400px 黑色操作栏；操作栏可调宽"
  current_step: "固定在栏顶；阶段与词语上下分组；上一步和更换词语为小文字入口"
  handoff: "第三层生成后自动进入挑选线索、继续发散；收起旧提示词及空回复区，保留完整图谱，明确任意一层可多选；已选清单与底部参考按钮同步显示数量"
  task_tabs: "生成图谱 / 挑选线索（已选计数） / 创意发散；三轮提示词只在生成图谱，选择及阅读在挑选线索，创意发散只给一段合并提示词（先找真实参考，再提2–3个方向），复制后在 AI 对话里继续；该步不放回复粘贴框、不在页面里解析参考或生成方向（FEI 2026-12-06）"
  action: "主操作统一14px/500、44px高，靠颜色和位置承担优先级；轻量复制/清空12px。按阶段区分生成/更新层次；待回复非空只显示本次生成动作"
  list: "轮次标题停驻于滚动区上沿，行标题与定位留有避让距离；字段标签与正文对齐"
  selection_detail: "查看已选线索用荧光绿文字与左箭头，轻量但明确可点；正文后分隔留白，选择状态用小标签/勾选图形，取消提示另起一行用较轻灰字"
  opening: "封面结构：顶部一句中文说明＋细线；中段为以荧光绿句号为圆心的轨道底图（三圈椭圆、刻度、19个以内节点），圆环和刻度在圈注标签处结束（标签以上约30px渐隐），与顶部说明线之间留出空白，不与横线相切；弧线在任务栏墨线上方约44px已淡尽，不与任务分栏相接；内圈与中圈只保留连线经过的节点，不放无含义的散点；节点避开标题；底部三任务为编辑式索引（墨线起头、不加竖分栏线、01/02/03 Space Grotesk 编号）。开场：绿块从左到右扫过 WORD 并保留，句号成为绿色圆点种子，种子连线从圆点边缘起笔，以弧线绕开绿块并留出空隙；字体迟到时按真实句号位置重画。圈注与底部任务同一套编号：01生成图谱/02挑选线索/03创意发散（种子长出一圈→选中一个节点→发散成绿点），页面上不出现两套01–03；三轮名称直觉闪现等只用于图谱页图例。圈注位置太靠近节点时改标在该圈最高的节点旁，不能静默消失；手机上内圈被标题遮挡时可省略01。不放 FIG 等无信息装饰编号。种子处有暖光，四角套准线与图谱画布共用。520px 以下任务改单列索引行"
  seed_examples: "输入框下“或者从这些词开始”：便利店／周末／户外／宠物／四季（FEI 2026-12-06指定），都是日常、人人有体验的生活词；点击只填入不提交，不与占位例词重复。首页不放隐私或技术说明"
  input: "咖啡作为示例；输入框和 START 同为40px高；START 外框与署名字宽相等、右沿对齐"
  interaction_feedback: "桌面分隔线常态荧光绿，保留拖动调宽；START 常态黑底绿字，按下时整块荧光绿、文字黑色"
  continuity: "页签返回恢复原工作位置及同一上下文的提示词/回复草稿；上下文变更重新生成提示词并清除失效回复；线索改变后旧参考须更新再提炼方向"
  small_screen: "画布与操作栏上下排，字排按容器重排；提示词与正文不因首页风格而缩小"
motion:
  selection: "选中填色与文字同步切换，不做造成低对比中间态的填色过渡"
  focus: "只强调真实来源；不添加持续呼吸、漂浮和无意义入场效果；唯一例外是首页待机微动，见 idle"
  tokens: "--ease-out cubic-bezier(0.22,1,0.36,1)；按压120ms、状态220ms、滑移340ms、显现860ms；不用回弹"
  opening: "字体就绪（最多等1.5s）后才播放，曲线 --ease-silk(0.22,0.61,0.36,1)／--ease-sweep(0.65,0,0.35,1)：三行字带轻微模糊上升（1200–1300ms）→荧光绿圆点种子落定（900ms）→任务淡入→三圈以圆点为圆心依次扩散（间隔260ms、各1900ms）、节点在水波推到时出现→唯一主线三段依次画出：圆点→01圈节点→02圈枢纽→03圈绿点。主线第一段从圆点边缘起笔，遇到 D 字形用最小弯度的二次曲线绕开；其余节点不连线；不放十字线和 SEED 字样。几何须按入场动画终态测量（量时把 CSS 入场动画跳到终点再恢复），否则圆心和起点会随上升中的字偏移。每次进入首页只播一次"
  idle: "FEI 2026-12-06批准的例外：首页待机微动。开场后7s开始，每8s一轮：圆点明暗4次；信号沿主线走一遍，节点放大、连线加深、圈注亮起。每段动画有明确时长，不用无限循环；输入框聚焦、点 START、切走标签页时停，失焦且输入框为空时恢复；减少动态效果下关闭"
  working: "新节点从来源位置按顺时针长出、连线同步画出；选中时一圈涟漪560ms；缩放/适应平滑过渡；页签指示线与图谱/列表底块滑动；计数跳动；详情分块依次淡入；列表选中像荧光笔划过"
  reduced: "prefers-reduced-motion 下全部直接到终态"
---

## 成品判断

- 检查首页、每轮图谱、列表、挑选线索与想法内容、参考卡片、错误和空状态，不能只验首页。
- 图谱中的连线来自实际来源记录；视觉样式不能暗示未记录的逻辑关系。
- 首页可有表现力，操作中的阅读尺寸和稳定入口必须保住。
- 选中联想应立即成为黑底荧光字，任何过渡帧也不能出现绿底绿字。
- 在真实宽度、字体加载与回退状态下检查字形、裁切、断行及按钮文字。

- 长图谱标题按圆形边界缩短显示，三行最多各五字并在末尾省略；详情保留全文。
- 更换词语仅由 START 提交；上一步/下一步不提交词语草稿。回复草稿只在当前页面会话内暂留，不写本地存储。

- 提示词按阶段提供必要任务、来源与格式；只保留一份上下文，空项目背景不输出占位段落。第一轮无需重复模板；第二、三轮只展示一份结构示例。核验与假设边界不可当作废话删除。
