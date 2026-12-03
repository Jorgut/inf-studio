---  
name: trend-article  
description: 基于最新科技与交互设计资讯，生成可选选题清单并附权威引用，确认后输出多语言文章与合规配图建议  
version: 0.1.0  
owner: Uncle Dan  
---  
  
# SKILL: trend-article  
  
## Goal  
- 在指定时间窗口内获取科技与交互设计相关最新资讯，生成可选选题清单，每个选题提供可核验引用链接。  
- 用户确认选题后，输出文章草稿，支持中文、英文、俄语、中英文双语等语言选项。  
- 提供配图建议，并在每张图下提供图源与许可信息，避免侵权。  
  
## Scope  
### In scope  
- 资讯来源抓取与交叉核验（最近 24 小时或最近 7 天）。  
- 选题筛选、角度建议、受众定位、标题备选。  
- 文章大纲与全文草稿输出，多语言版本。  
- 配图建议与图源信息整理（链接与许可说明）。  
  
### Out of scope  
- 复制付费墙内容或绕过登录限制。  
- 生成虚假引用或不可核验的“传闻”。  
- 使用不明版权来源的图片作为最终配图。  
- 代替用户在任何平台直接发布内容。  
  
## Inputs  
- Time window:  
- default: last_7_days  
- options: last_24_hours, last_7_days  
- Topic focus:  
- required keywords: "tech", "HCI", "interaction design", "UX", "AI", "product design"  
- optional keywords: user provided  
- Platforms:  
- default: Google News + TechCrunch + The Verge + Wired + Ars Technica + Google Blog + Apple Newsroom + Microsoft Blog  
- optional: Yahoo News, X(Twitter) trending pages, company pressrooms, academic labs, standards bodies  
- Language output:  
- default: zh  
- options: zh, en, ru, zh_en_bilingual  
- Article length:  
- default: 900-1400 zh words (or 700-1100 en words)  
- options: short, standard, long  
- Brand context:  
- required: brand positioning one sentence  
- optional: target audience, tone keywords, channels (WeChat, X, LinkedIn, Substack), CTA preference  
  
## Outputs  
- Topic shortlist:  
- 5-8 topics, each includes:  
- working title  
- one-sentence angle  
- why now (time-sensitive hook)  
- target audience  
- 3-5 citations (direct URLs)  
- recommended image direction + source candidates  
- Selected topic package:  
- final title set (3-5 options)  
- outline (H2/H3)  
- draft article in requested language(s)  
- image list with source and license notes  
  
## Sources and citation rules  
- Priority order:  
1) first-party sources: official blogs, pressrooms, release notes, standards orgs  
2) reputable reporting: major tech media  
3) secondary commentary only if it cites primary sources  
- Every topic must have:  
- at least 1 first-party citation OR 2 independent reputable sources  
- Citations must be:  
- direct URLs, not shortened  
- placed immediately after the claim they support  
- If sources conflict:  
- report the conflict, list both sources, do not guess  
  
## Image policy  
- Allowed:  
- official press kits, newsroom assets with reuse terms  
- Wikimedia Commons with license info  
- Unsplash or Pexels with license info  
- self-produced screenshots of your own work or UI you have rights to use  
- Not allowed:  
- random images without license or attribution terms  
- images from social media reposts without original license  
- Each image suggestion must include:  
- image idea  
- candidate source URL  
- license or usage note  
- credit line text to place under the image  
  
## Procedure  
1) Prepare  
- Confirm inputs:  
- time window, language, brand positioning, keywords, preferred channels  
- If brand context missing:  
- ask for one-sentence brand positioning and target audience before continuing  
  
2) Collect news  
- Use web search tools to gather 15-25 candidate items within the time window.  
- Include at least:  
- 5 first-party items (company blogs, pressrooms, release notes)  
- 5 reputable media items  
- Record for each item:  
- title, publisher, publish date, 2-3 key facts, URL  
  
3) Filter and score  
- Keep items that match:  
- tech + interaction/UX/HCI relevance  
- strong user impact, product impact, or design process impact  
- freshness and discussion momentum  
- Exclude items that are:  
- purely rumor without primary confirmation  
- duplicated across outlets without new information  
  
4) Produce topic shortlist  
- Generate 5-8 topics.  
- For each topic:  
- ensure citations meet rules  
- propose 1-2 angles tailored to WeChat and international platforms  
- propose 1 primary image direction with 2 source candidates  
  
5) Ask user to choose  
- Present the shortlist.  
- Ask the user to pick:  
- topic number  
- language option  
- length option  
- platform priority (WeChat, X, LinkedIn, Substack)  
- Do not draft the full article before selection.  
  
6) Draft  
- Create:  
- 3-5 headline options  
- structured outline  
- full draft with:  
- clear lede  
- 3-5 sections with headings  
- 1 practical takeaway list for designers or product teams  
- closing CTA aligned to brand  
- Add citations inline for factual claims.  
  
7) Images  
- Provide 2-4 image suggestions.  
- For each:  
- source URL  
- license note  
- credit line  
- placement suggestion (cover, section break, data point)  
  
## Verification  
- Check recency:  
- all citations within the time window unless labeled as background  
- Check credibility:  
- each topic has required citation structure  
- Check rights:  
- every image includes source and license note  
- Check language output:  
- if bilingual, both versions align in meaning and structure  
  
## Failure handling  
- If web access is blocked or certificate errors occur:  
- switch to alternative sources  
- reduce scope to first-party sources  
- report which sources failed and why  
- If insufficient news within window:  
- expand window to 14 days only with user approval  
- If images lack clear licensing:  
- replace with official press assets or Wikimedia Commons options  
  
## Example user prompt  
- “使用 trend-article。时间窗口 last_24_hours。主题聚焦 HCI + AI + 产品设计。输出 zh_en_bilingual。渠道 WeChat + LinkedIn。品牌定位：ArchIntera，面向设计师与产品经理，偏理性分析与实操建议。”  
  
## Changelog  
- v0.1.0: initial version