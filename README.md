<picture><source media="(prefers-color-scheme: dark)" srcset=".github/banner-dark.png"><img src=".github/banner-light.png" alt="Awesome AI Brand Logos" width="100%"></picture>

# Awesome AI Brand Logos

The logos of AI brands (labs, models, providers, gateways, agents and apps) as SVG files, each in the
version for a light page and the version for a dark page. By [Manifest](https://manifest.build).

## Use a logo

Every file has a URL, served by jsDelivr straight from this repository.

```
https://cdn.jsdelivr.net/gh/mnfst/awesome-ai-brand-logos@1/logos/openai/mark-dark.svg
```

The path is `logos/<brand>/<shape>-<page>.svg`.

Every SVG has a PNG at the same path, ending in `.png`: transparent background, 256 px high
and at most 1024 px wide.

| Shape      | What it is                              | Example |
| ---------- | --------------------------------------- | ------- |
| `mark`     | The symbol alone                        | <img src="logos/claude/mark-light.svg" height="28" alt="Claude mark"> |
| `wordmark` | The name in its lettering               | <picture><source media="(prefers-color-scheme: dark)" srcset="logos/claude/wordmark-dark.svg"><img src="logos/claude/wordmark-light.svg" height="22" alt="Claude wordmark"></picture> |
| `lockup`   | The full logo, the symbol with the name | <picture><source media="(prefers-color-scheme: dark)" srcset="logos/claude/lockup-dark.svg"><img src="logos/claude/lockup-light.svg" height="28" alt="Claude lockup"></picture> |

| Page    | What it is                                                | Example |
| ------- | --------------------------------------------------------- | ------- |
| `light` | The logo to show on a light page                          | <img src=".github/examples/page-light.svg" height="48" alt="Claude lockup on a light page"> |
| `dark`  | The logo to show on a dark page, when the brand draws one | <img src=".github/examples/page-dark.svg" height="48" alt="Claude lockup on a dark page"> |

A brand has only the shapes its owner draws. When a brand has no `dark` file, its `light`
file reads on both pages. Some brands also have a `black` and a `white` file, the logo in
one colour.

[`index.json`](index.json) lists every brand. `category` is the brand's main category and `categories` every
category it belongs to: Kimi is a model and an app. For each one, `light` and `dark` give the file
of each shape for that page, and `default` the file to show when one logo is enough.

`@1` follows every release of major version 1. Pin an exact tag to freeze a logo.

When a brand changes its logo, the new files take the same paths. The files it had before stay
under `logos/<brand>/v1/`, then `v2/`, and `version` in `index.json` gives the current number.

## Logos

[COVERAGE.md](COVERAGE.md) lists the brands that still wait for a logo, by category, with the issue of each.

<!-- LOGOS:START -->
### Labs (66)

The companies that train models.

<table>
<tr>
<td align="center" width="140"><a href="logos/zeroone"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/zeroone/mark-dark.svg"><img src="logos/zeroone/mark-light.svg" width="48" height="48" alt="01.AI (零一万物)"></picture></a><br><sub>01.AI</sub></td>
<td align="center" width="140"><a href="logos/ai2"><img src="logos/ai2/mark-light.svg" width="48" height="48" alt="Ai2"></a><br><sub>Ai2</sub></td>
<td align="center" width="140"><a href="logos/ai21"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ai21/mark-dark.svg"><img src="logos/ai21/mark-light.svg" width="48" height="48" alt="Ai21Labs (Jamba)"></picture></a><br><sub>Ai21Labs</sub></td>
<td align="center" width="140"><a href="logos/aionlabs"><img src="logos/aionlabs/mark-light.svg" width="48" height="48" alt="AionLabs"></a><br><sub>AionLabs</sub></td>
<td align="center" width="140"><a href="logos/alephalpha"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/alephalpha/mark-dark.svg"><img src="logos/alephalpha/mark-light.svg" width="48" height="48" alt="AlephAlpha"></picture></a><br><sub>AlephAlpha</sub></td>
<td align="center" width="140"><a href="logos/alibaba"><img src="logos/alibaba/mark-light.svg" width="48" height="48" alt="Alibaba"></a><br><sub>Alibaba</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/antgroup"><img src="logos/antgroup/mark-light.svg" width="48" height="48" alt="AntGroup"></a><br><sub>AntGroup</sub></td>
<td align="center" width="140"><a href="logos/anthropic"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/anthropic/mark-dark.svg"><img src="logos/anthropic/mark-light.svg" width="48" height="48" alt="Anthropic"></picture></a><br><sub>Anthropic</sub></td>
<td align="center" width="140"><a href="logos/apple"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/apple/mark-dark.svg"><img src="logos/apple/mark-light.svg" width="48" height="48" alt="Apple"></picture></a><br><sub>Apple</sub></td>
<td align="center" width="140"><a href="logos/arcee"><img src="logos/arcee/mark-light.svg" width="48" height="48" alt="Arcee"></a><br><sub>Arcee</sub></td>
<td align="center" width="140"><a href="logos/assemblyai"><img src="logos/assemblyai/mark-light.svg" width="48" height="48" alt="AssemblyAI"></a><br><sub>AssemblyAI</sub></td>
<td align="center" width="140"><a href="logos/baai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/baai/mark-dark.svg"><img src="logos/baai/mark-light.svg" width="48" height="48" alt="BAAI (智源研究院)"></picture></a><br><sub>BAAI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/baichuan"><img src="logos/baichuan/mark-light.svg" width="48" height="48" alt="Baichuan (百川)"></a><br><sub>Baichuan</sub></td>
<td align="center" width="140"><a href="logos/baidu"><img src="logos/baidu/mark-light.svg" width="48" height="48" alt="Baidu"></a><br><sub>Baidu</sub></td>
<td align="center" width="140"><a href="logos/bfl"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/bfl/mark-dark.svg"><img src="logos/bfl/mark-light.svg" width="48" height="48" alt="Black Forest Labs (bfl)"></picture></a><br><sub>Black Forest Labs</sub></td>
<td align="center" width="140"><a href="logos/briaai"><img src="logos/briaai/mark-light.svg" width="48" height="48" alt="BRIA AI"></a><br><sub>BRIA AI</sub></td>
<td align="center" width="140"><a href="logos/bytedance"><img src="logos/bytedance/mark-light.svg" width="48" height="48" alt="ByteDance"></a><br><sub>ByteDance</sub></td>
<td align="center" width="140"><a href="logos/cartesia"><img src="logos/cartesia/mark-light.svg" width="48" height="48" alt="Cartesia"></a><br><sub>Cartesia</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/cohere"><img src="logos/cohere/mark-light.svg" width="48" height="48" alt="Cohere"></a><br><sub>Cohere</sub></td>
<td align="center" width="140"><a href="logos/decart"><img src="logos/decart/mark-light.svg" width="48" height="48" alt="Decart"></a><br><sub>Decart</sub></td>
<td align="center" width="140"><a href="logos/deepcogito"><img src="logos/deepcogito/mark-light.svg" width="48" height="48" alt="Deep Cogito"></a><br><sub>Deep Cogito</sub></td>
<td align="center" width="140"><a href="logos/deepmind"><img src="logos/deepmind/mark-light.svg" width="48" height="48" alt="DeepMind (Google)"></a><br><sub>DeepMind</sub></td>
<td align="center" width="140"><a href="logos/deepseek"><img src="logos/deepseek/mark-light.svg" width="48" height="48" alt="DeepSeek"></a><br><sub>DeepSeek</sub></td>
<td align="center" width="140"><a href="logos/elevenlabs"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/elevenlabs/mark-dark.svg"><img src="logos/elevenlabs/mark-light.svg" width="48" height="48" alt="ElevenLabs"></picture></a><br><sub>ElevenLabs</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/elorian"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/elorian/mark-dark.svg"><img src="logos/elorian/mark-light.svg" width="48" height="48" alt="Elorian"></picture></a><br><sub>Elorian</sub></td>
<td align="center" width="140"><a href="logos/essentialai"><img src="logos/essentialai/mark-light.svg" width="48" height="48" alt="Essential AI"></a><br><sub>Essential AI</sub></td>
<td align="center" width="140"><a href="logos/fishaudio"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/fishaudio/mark-dark.svg"><img src="logos/fishaudio/mark-light.svg" width="48" height="48" alt="FishAudio (Bert)"></picture></a><br><sub>FishAudio</sub></td>
<td align="center" width="140"><a href="logos/google"><img src="logos/google/mark-light.svg" width="48" height="48" alt="Google"></a><br><sub>Google</sub></td>
<td align="center" width="140"><a href="logos/huawei"><img src="logos/huawei/mark-light.svg" width="48" height="48" alt="Huawei"></a><br><sub>Huawei</sub></td>
<td align="center" width="140"><a href="logos/ibm"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ibm/mark-dark.svg"><img src="logos/ibm/mark-light.svg" width="48" height="48" alt="IBM (Granite)"></picture></a><br><sub>IBM</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/inception"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/inception/mark-dark.svg"><img src="logos/inception/mark-light.svg" width="48" height="48" alt="Inception Labs"></picture></a><br><sub>Inception Labs</sub></td>
<td align="center" width="140"><a href="logos/inflection"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/inflection/mark-dark.svg"><img src="logos/inflection/mark-light.svg" width="48" height="48" alt="Inflection"></picture></a><br><sub>Inflection</sub></td>
<td align="center" width="140"><a href="logos/internlm"><img src="logos/internlm/mark-light.svg" width="48" height="48" alt="InternLM"></a><br><sub>InternLM</sub></td>
<td align="center" width="140"><a href="logos/lg"><img src="logos/lg/mark-light.svg" width="48" height="48" alt="LG AI (KMMLU/EXAONE)"></a><br><sub>LG AI</sub></td>
<td align="center" width="140"><a href="logos/liquid"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/liquid/mark-dark.svg"><img src="logos/liquid/mark-light.svg" width="48" height="48" alt="Liquid"></picture></a><br><sub>Liquid</sub></td>
<td align="center" width="140"><a href="logos/meta"><img src="logos/meta/mark-light.svg" width="48" height="48" alt="Meta"></a><br><sub>Meta</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/microsoft"><img src="logos/microsoft/mark-light.svg" width="48" height="48" alt="Microsoft"></a><br><sub>Microsoft</sub></td>
<td align="center" width="140"><a href="logos/minimax"><img src="logos/minimax/mark-light.svg" width="48" height="48" alt="Minimax"></a><br><sub>Minimax</sub></td>
<td align="center" width="140"><a href="logos/mistral"><img src="logos/mistral/mark-light.svg" width="48" height="48" alt="Mistral"></a><br><sub>Mistral</sub></td>
<td align="center" width="140"><a href="logos/moonshot"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/moonshot/mark-dark.svg"><img src="logos/moonshot/mark-light.svg" width="48" height="48" alt="Moonshot (月之暗面)"></picture></a><br><sub>Moonshot</sub></td>
<td align="center" width="140"><a href="logos/morph"><img src="logos/morph/mark-light.svg" width="48" height="48" alt="Morph"></a><br><sub>Morph</sub></td>
<td align="center" width="140"><a href="logos/nomic-ai"><img src="logos/nomic-ai/mark-light.svg" width="48" height="48" alt="Nomic AI"></a><br><sub>Nomic AI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/nousresearch"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/nousresearch/mark-dark.svg"><img src="logos/nousresearch/mark-light.svg" width="48" height="48" alt="NousResearch (Hermes)"></picture></a><br><sub>NousResearch</sub></td>
<td align="center" width="140"><a href="logos/nvidia"><img src="logos/nvidia/mark-light.svg" width="48" height="48" alt="Nvidia (Nemotron)"></a><br><sub>Nvidia</sub></td>
<td align="center" width="140"><a href="logos/openai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/openai/mark-dark.svg"><img src="logos/openai/mark-light.svg" width="48" height="48" alt="OpenAI (ChatGPT)"></picture></a><br><sub>OpenAI</sub></td>
<td align="center" width="140"><a href="logos/openbmb"><img src="logos/openbmb/mark-light.svg" width="48" height="48" alt="OpenBMB"></a><br><sub>OpenBMB</sub></td>
<td align="center" width="140"><a href="logos/perceptron"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/perceptron/mark-dark.svg"><img src="logos/perceptron/mark-light.svg" width="48" height="48" alt="Perceptron"></picture></a><br><sub>Perceptron</sub></td>
<td align="center" width="140"><a href="logos/perplexity"><img src="logos/perplexity/mark-light.svg" width="48" height="48" alt="Perplexity"></a><br><sub>Perplexity</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/poolside"><img src="logos/poolside/mark-light.svg" width="48" height="48" alt="Poolside"></a><br><sub>Poolside</sub></td>
<td align="center" width="140"><a href="logos/prunaai"><img src="logos/prunaai/mark-light.svg" width="48" height="48" alt="Pruna AI"></a><br><sub>Pruna AI</sub></td>
<td align="center" width="140"><a href="logos/recursive"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/recursive/mark-dark.svg"><img src="logos/recursive/mark-light.svg" width="48" height="48" alt="Recursive"></picture></a><br><sub>Recursive</sub></td>
<td align="center" width="140"><a href="logos/reflection"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/reflection/mark-dark.svg"><img src="logos/reflection/mark-light.svg" width="48" height="48" alt="Reflection"></picture></a><br><sub>Reflection</sub></td>
<td align="center" width="140"><a href="logos/reka"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/reka/mark-dark.svg"><img src="logos/reka/mark-light.svg" width="48" height="48" alt="Reka"></picture></a><br><sub>Reka</sub></td>
<td align="center" width="140"><a href="logos/relace"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/relace/mark-dark.svg"><img src="logos/relace/mark-light.svg" width="48" height="48" alt="Relace"></picture></a><br><sub>Relace</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/reve"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/reve/mark-dark.svg"><img src="logos/reve/mark-light.svg" width="48" height="48" alt="Reve"></picture></a><br><sub>Reve</sub></td>
<td align="center" width="140"><a href="logos/sakana"><img src="logos/sakana/mark-light.svg" width="48" height="48" alt="Sakana"></a><br><sub>Sakana</sub></td>
<td align="center" width="140"><a href="logos/salesforce-ai"><img src="logos/salesforce-ai/mark-light.svg" width="48" height="48" alt="Salesforce AI"></a><br><sub>Salesforce AI</sub></td>
<td align="center" width="140"><a href="logos/stability"><img src="logos/stability/mark-light.svg" width="48" height="48" alt="Stability (StableDiffusion)"></a><br><sub>Stability</sub></td>
<td align="center" width="140"><a href="logos/stepfun"><img src="logos/stepfun/mark-light.svg" width="48" height="48" alt="Stepfun (阶跃星辰)"></a><br><sub>Stepfun</sub></td>
<td align="center" width="140"><a href="logos/tii"><img src="logos/tii/mark-light.svg" width="48" height="48" alt="Technology Innovation Institute (Falcon)"></a><br><sub>Technology Innovation Institute</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/tencent"><img src="logos/tencent/mark-light.svg" width="48" height="48" alt="Tencent"></a><br><sub>Tencent</sub></td>
<td align="center" width="140"><a href="logos/upstage"><img src="logos/upstage/mark-light.svg" width="48" height="48" alt="Upstage"></a><br><sub>Upstage</sub></td>
<td align="center" width="140"><a href="logos/voyage"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/voyage/mark-dark.svg"><img src="logos/voyage/mark-light.svg" width="48" height="48" alt="Voyage"></picture></a><br><sub>Voyage</sub></td>
<td align="center" width="140"><a href="logos/xai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/xai/mark-dark.svg"><img src="logos/xai/mark-light.svg" width="48" height="48" alt="xAI"></picture></a><br><sub>xAI</sub></td>
<td align="center" width="140"><a href="logos/xiaomi"><img src="logos/xiaomi/mark-light.svg" width="48" height="48" alt="Xiaomi"></a><br><sub>Xiaomi</sub></td>
<td align="center" width="140"><a href="logos/zhipu"><img src="logos/zhipu/mark-light.svg" width="48" height="48" alt="Zhipu (智谱)"></a><br><sub>Zhipu</sub></td>
</tr>
</table>

### Providers (172)

The services that run models.

<table>
<tr>
<td align="center" width="140"><a href="logos/ai302"><img src="logos/ai302/mark-light.svg" width="48" height="48" alt="302.AI"></a><br><sub>302.AI</sub></td>
<td align="center" width="140"><a href="logos/abliteration-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/abliteration-ai/lockup-dark.svg"><img src="logos/abliteration-ai/lockup-light.svg" width="48" height="48" alt="abliteration.ai"></picture></a><br><sub>abliteration.ai</sub></td>
<td align="center" width="140"><a href="logos/agentvoice"><img src="logos/agentvoice/mark-light.svg" width="48" height="48" alt="AgentVoice"></a><br><sub>AgentVoice</sub></td>
<td align="center" width="140"><a href="logos/aistudio"><img src="logos/aistudio/mark-light.svg" width="48" height="48" alt="AI Studio (Google)"></a><br><sub>AI Studio</sub></td>
<td align="center" width="140"><a href="logos/aiand"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/aiand/lockup-dark.svg"><img src="logos/aiand/lockup-light.svg" width="48" height="48" alt="ai&"></picture></a><br><sub>ai&</sub></td>
<td align="center" width="140"><a href="logos/ai360"><img src="logos/ai360/mark-light.svg" width="48" height="48" alt="Ai360 (360智脑)"></a><br><sub>Ai360</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/aimass"><img src="logos/aimass/mark-light.svg" width="48" height="48" alt="AiMass (紫东太初)"></a><br><sub>AiMass</sub></td>
<td align="center" width="140"><a href="logos/akashchat"><img src="logos/akashchat/mark-light.svg" width="48" height="48" alt="AkashChat"></a><br><sub>AkashChat</sub></td>
<td align="center" width="140"><a href="logos/alibabacloud"><img src="logos/alibabacloud/mark-light.svg" width="48" height="48" alt="AlibabaCloud (阿里云)"></a><br><sub>AlibabaCloud</sub></td>
<td align="center" width="140"><a href="logos/amdradeoncloud"><img src="logos/amdradeoncloud/mark-light.svg" width="48" height="48" alt="AMD Radeon Cloud"></a><br><sub>AMD Radeon Cloud</sub></td>
<td align="center" width="140"><a href="logos/amd"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/amd/mark-dark.svg"><img src="logos/amd/mark-light.svg" width="48" height="48" alt="AMD Token Factory (China)"></picture></a><br><sub>AMD Token Factory</sub></td>
<td align="center" width="140"><a href="logos/anspire"><img src="logos/anspire/mark-light.svg" width="48" height="48" alt="Anspire"></a><br><sub>Anspire</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/anyscale"><img src="logos/anyscale/mark-light.svg" width="48" height="48" alt="Anyscale"></a><br><sub>Anyscale</sub></td>
<td align="center" width="140"><a href="logos/apertis"><img src="logos/apertis/mark-light.svg" width="48" height="48" alt="Apertis"></a><br><sub>Apertis</sub></td>
<td align="center" width="140"><a href="logos/atlascloud"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/atlascloud/mark-dark.svg"><img src="logos/atlascloud/mark-light.svg" width="48" height="48" alt="AtlasCloud"></picture></a><br><sub>AtlasCloud</sub></td>
<td align="center" width="140"><a href="logos/augure"><img src="logos/augure/mark-light.svg" width="48" height="48" alt="Augure"></a><br><sub>Augure</sub></td>
<td align="center" width="140"><a href="logos/aws"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/aws/mark-dark.svg"><img src="logos/aws/mark-light.svg" width="48" height="48" alt="AWS"></picture></a><br><sub>AWS</sub></td>
<td align="center" width="140"><a href="logos/azureai"><img src="logos/azureai/mark-light.svg" width="48" height="48" alt="AzureAI"></a><br><sub>AzureAI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/baiducloud"><img src="logos/baiducloud/mark-light.svg" width="48" height="48" alt="BaiduCloud (百度智能云)"></a><br><sub>BaiduCloud</sub></td>
<td align="center" width="140"><a href="logos/bailian"><img src="logos/bailian/mark-light.svg" width="48" height="48" alt="Bailian (阿里云百炼)"></a><br><sub>Bailian</sub></td>
<td align="center" width="140"><a href="logos/baseten"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/baseten/mark-dark.svg"><img src="logos/baseten/mark-light.svg" width="48" height="48" alt="Baseten"></picture></a><br><sub>Baseten</sub></td>
<td align="center" width="140"><a href="logos/bedrock"><img src="logos/bedrock/mark-light.svg" width="48" height="48" alt="Bedrock (AWS)"></a><br><sub>Bedrock</sub></td>
<td align="center" width="140"><a href="logos/bilibili"><img src="logos/bilibili/mark-light.svg" width="48" height="48" alt="Bilibili (哔哩哔哩)"></a><br><sub>Bilibili</sub></td>
<td align="center" width="140"><a href="logos/bocha"><img src="logos/bocha/mark-light.svg" width="48" height="48" alt="Bocha (博查)"></a><br><sub>Bocha</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/brave"><img src="logos/brave/mark-light.svg" width="48" height="48" alt="Brave"></a><br><sub>Brave</sub></td>
<td align="center" width="140"><a href="logos/bright-data"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/bright-data/lockup-dark.svg"><img src="logos/bright-data/lockup-light.svg" width="48" height="48" alt="Bright Data"></picture></a><br><sub>Bright Data</sub></td>
<td align="center" width="140"><a href="logos/browserless"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/browserless/mark-dark.svg"><img src="logos/browserless/mark-light.svg" width="48" height="48" alt="Browserless"></picture></a><br><sub>Browserless</sub></td>
<td align="center" width="140"><a href="logos/burncloud"><img src="logos/burncloud/mark-light.svg" width="48" height="48" alt="BurnCloud"></a><br><sub>BurnCloud</sub></td>
<td align="center" width="140"><a href="logos/byteplus"><img src="logos/byteplus/mark-light.svg" width="48" height="48" alt="BytePlus"></a><br><sub>BytePlus</sub></td>
<td align="center" width="140"><a href="logos/centml"><img src="logos/centml/mark-light.svg" width="48" height="48" alt="CentML"></a><br><sub>CentML</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/cerebras"><img src="logos/cerebras/mark-light.svg" width="48" height="48" alt="Cerebras"></a><br><sub>Cerebras</sub></td>
<td align="center" width="140"><a href="logos/hyper"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/hyper/lockup-dark.svg"><img src="logos/hyper/lockup-light.svg" width="48" height="48" alt="Charm Hyper"></picture></a><br><sub>Charm Hyper</sub></td>
<td align="center" width="140"><a href="logos/cheaperinference"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/cheaperinference/mark-dark.svg"><img src="logos/cheaperinference/mark-light.svg" width="48" height="48" alt="Cheaper Inference"></picture></a><br><sub>Cheaper Inference</sub></td>
<td align="center" width="140"><a href="logos/chutes"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/chutes/mark-dark.svg"><img src="logos/chutes/mark-light.svg" width="48" height="48" alt="Chutes"></picture></a><br><sub>Chutes</sub></td>
<td align="center" width="140"><a href="logos/cirrascale"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/cirrascale/lockup-dark.svg"><img src="logos/cirrascale/lockup-light.svg" width="48" height="48" alt="Cirrascale"></picture></a><br><sub>Cirrascale</sub></td>
<td align="center" width="140"><a href="logos/civitai"><img src="logos/civitai/mark-light.svg" width="48" height="48" alt="Civitai"></a><br><sub>Civitai</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/clarifai"><img src="logos/clarifai/mark-light.svg" width="48" height="48" alt="Clarifai"></a><br><sub>Clarifai</sub></td>
<td align="center" width="140"><a href="logos/cloudsway"><img src="logos/cloudsway/mark-light.svg" width="48" height="48" alt="Cloudsway"></a><br><sub>Cloudsway</sub></td>
<td align="center" width="140"><a href="logos/cometapi"><img src="logos/cometapi/mark-light.svg" width="48" height="48" alt="Comet API"></a><br><sub>Comet API</sub></td>
<td align="center" width="140"><a href="logos/confidential-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/confidential-ai/mark-dark.svg"><img src="logos/confidential-ai/mark-light.svg" width="48" height="48" alt="Confidential AI"></picture></a><br><sub>Confidential AI</sub></td>
<td align="center" width="140"><a href="logos/coralbricks"><img src="logos/coralbricks/mark-light.svg" width="48" height="48" alt="CoralBricks"></a><br><sub>CoralBricks</sub></td>
<td align="center" width="140"><a href="logos/crusoe"><img src="logos/crusoe/mark-light.svg" width="48" height="48" alt="Crusoe"></a><br><sub>Crusoe</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/databricks"><img src="logos/databricks/mark-light.svg" width="48" height="48" alt="Databricks"></a><br><sub>Databricks</sub></td>
<td align="center" width="140"><a href="logos/deepgram"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/deepgram/mark-dark.svg"><img src="logos/deepgram/mark-light.svg" width="48" height="48" alt="Deepgram"></picture></a><br><sub>Deepgram</sub></td>
<td align="center" width="140"><a href="logos/deepinfra"><img src="logos/deepinfra/mark-light.svg" width="48" height="48" alt="DeepInfra"></a><br><sub>DeepInfra</sub></td>
<td align="center" width="140"><a href="logos/digitalocean"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/digitalocean/mark-dark.svg"><img src="logos/digitalocean/mark-light.svg" width="48" height="48" alt="DigitalOcean"></picture></a><br><sub>DigitalOcean</sub></td>
<td align="center" width="140"><a href="logos/dinference"><img src="logos/dinference/mark-light.svg" width="48" height="48" alt="DInference"></a><br><sub>DInference</sub></td>
<td align="center" width="140"><a href="logos/dothoosh"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/dothoosh/mark-dark.svg"><img src="logos/dothoosh/mark-light.svg" width="48" height="48" alt="DotHoosh"></picture></a><br><sub>DotHoosh</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/empiriolabs"><img src="logos/empiriolabs/mark-light.svg" width="48" height="48" alt="EmpirioLabs AI"></a><br><sub>EmpirioLabs AI</sub></td>
<td align="center" width="140"><a href="logos/entrim"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/entrim/mark-dark.svg"><img src="logos/entrim/mark-light.svg" width="48" height="48" alt="Entrim"></picture></a><br><sub>Entrim</sub></td>
<td align="center" width="140"><a href="logos/everruns"><img src="logos/everruns/mark-light.svg" width="48" height="48" alt="Everruns"></a><br><sub>Everruns</sub></td>
<td align="center" width="140"><a href="logos/evroc"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/evroc/mark-dark.svg"><img src="logos/evroc/mark-light.svg" width="48" height="48" alt="evroc"></picture></a><br><sub>evroc</sub></td>
<td align="center" width="140"><a href="logos/exa"><img src="logos/exa/mark-light.svg" width="48" height="48" alt="Exa"></a><br><sub>Exa</sub></td>
<td align="center" width="140"><a href="logos/fal"><img src="logos/fal/mark-light.svg" width="48" height="48" alt="Fal"></a><br><sub>Fal</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/featherless"><img src="logos/featherless/mark-light.svg" width="48" height="48" alt="Featherless.ai"></a><br><sub>Featherless.ai</sub></td>
<td align="center" width="140"><a href="logos/fireworks"><img src="logos/fireworks/mark-light.svg" width="48" height="48" alt="Fireworks"></a><br><sub>Fireworks</sub></td>
<td align="center" width="140"><a href="logos/flexai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/flexai/mark-dark.svg"><img src="logos/flexai/mark-light.svg" width="48" height="48" alt="FlexAI"></picture></a><br><sub>FlexAI</sub></td>
<td align="center" width="140"><a href="logos/fortytwo"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/fortytwo/lockup-dark.svg"><img src="logos/fortytwo/lockup-light.svg" width="48" height="48" alt="Fortytwo"></picture></a><br><sub>Fortytwo</sub></td>
<td align="center" width="140"><a href="logos/friendli"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/friendli/mark-dark.svg"><img src="logos/friendli/mark-light.svg" width="48" height="48" alt="Friendli"></picture></a><br><sub>Friendli</sub></td>
<td align="center" width="140"><a href="logos/giteeai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/giteeai/mark-dark.svg"><img src="logos/giteeai/mark-light.svg" width="48" height="48" alt="GiteeAI"></picture></a><br><sub>GiteeAI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/github"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/github/mark-dark.svg"><img src="logos/github/mark-light.svg" width="48" height="48" alt="Github"></picture></a><br><sub>Github</sub></td>
<td align="center" width="140"><a href="logos/gmicloud"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/gmicloud/mark-dark.svg"><img src="logos/gmicloud/mark-light.svg" width="48" height="48" alt="GMI Cloud"></picture></a><br><sub>GMI Cloud</sub></td>
<td align="center" width="140"><a href="logos/googlecloud"><img src="logos/googlecloud/mark-light.svg" width="48" height="48" alt="GoogleCloud"></a><br><sub>GoogleCloud</sub></td>
<td align="center" width="140"><a href="logos/greenpt"><img src="logos/greenpt/mark-light.svg" width="48" height="48" alt="GreenPT"></a><br><sub>GreenPT</sub></td>
<td align="center" width="140"><a href="logos/groq"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/groq/mark-dark.svg"><img src="logos/groq/mark-light.svg" width="48" height="48" alt="Groq"></picture></a><br><sub>Groq</sub></td>
<td align="center" width="140"><a href="logos/hetzner"><img src="logos/hetzner/mark-light.svg" width="48" height="48" alt="Hetzner"></a><br><sub>Hetzner</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/higress"><img src="logos/higress/mark-light.svg" width="48" height="48" alt="Higress"></a><br><sub>Higress</sub></td>
<td align="center" width="140"><a href="logos/huaweicloud"><img src="logos/huaweicloud/mark-light.svg" width="48" height="48" alt="HuaweiCloud (华为云)"></a><br><sub>HuaweiCloud</sub></td>
<td align="center" width="140"><a href="logos/huggingface"><img src="logos/huggingface/mark-light.svg" width="48" height="48" alt="HuggingFace"></a><br><sub>HuggingFace</sub></td>
<td align="center" width="140"><a href="logos/hyperbolic"><img src="logos/hyperbolic/mark-light.svg" width="48" height="48" alt="Hyperbolic"></a><br><sub>Hyperbolic</sub></td>
<td align="center" width="140"><a href="logos/iflytekcloud"><img src="logos/iflytekcloud/mark-light.svg" width="48" height="48" alt="IFlyTekCloud (讯飞开放平台)"></a><br><sub>IFlyTekCloud</sub></td>
<td align="center" width="140"><a href="logos/inceptron"><img src="logos/inceptron/mark-light.svg" width="48" height="48" alt="Inceptron"></a><br><sub>Inceptron</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/inco"><img src="logos/inco/mark-light.svg" width="48" height="48" alt="Inco"></a><br><sub>Inco</sub></td>
<td align="center" width="140"><a href="logos/inferact-vllm"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/inferact-vllm/mark-dark.svg"><img src="logos/inferact-vllm/mark-light.svg" width="48" height="48" alt="Inferact vLLM"></picture></a><br><sub>Inferact vLLM</sub></td>
<td align="center" width="140"><a href="logos/inference"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/inference/mark-dark.svg"><img src="logos/inference/mark-light.svg" width="48" height="48" alt="Inference"></picture></a><br><sub>Inference</sub></td>
<td align="center" width="140"><a href="logos/inference-coop"><img src="logos/inference-coop/mark-light.svg" width="48" height="48" alt="Inference Cooperative"></a><br><sub>Inference Cooperative</sub></td>
<td align="center" width="140"><a href="logos/infermatic"><img src="logos/infermatic/mark-light.svg" width="48" height="48" alt="Infermatic"></a><br><sub>Infermatic</sub></td>
<td align="center" width="140"><a href="logos/inferx"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/inferx/mark-dark.svg"><img src="logos/inferx/mark-light.svg" width="48" height="48" alt="InferX"></picture></a><br><sub>InferX</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/infinigence"><img src="logos/infinigence/mark-light.svg" width="48" height="48" alt="Infinigence (无问芯穹)"></a><br><sub>Infinigence</sub></td>
<td align="center" width="140"><a href="logos/infomaniak"><img src="logos/infomaniak/mark-light.svg" width="48" height="48" alt="Infomaniak"></a><br><sub>Infomaniak</sub></td>
<td align="center" width="140"><a href="logos/ionet"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ionet/mark-dark.svg"><img src="logos/ionet/mark-light.svg" width="48" height="48" alt="io.net"></picture></a><br><sub>io.net</sub></td>
<td align="center" width="140"><a href="logos/ionstream"><img src="logos/ionstream/lockup-light.svg" width="48" height="48" alt="Ionstream"></a><br><sub>Ionstream</sub></td>
<td align="center" width="140"><a href="logos/jiekou"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/jiekou/lockup-dark.svg"><img src="logos/jiekou/lockup-light.svg" width="48" height="48" alt="Jiekou.AI"></picture></a><br><sub>Jiekou.AI</sub></td>
<td align="center" width="140"><a href="logos/jina"><img src="logos/jina/mark-light.svg" width="48" height="48" alt="Jina AI"></a><br><sub>Jina AI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/kagi"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/kagi/mark-dark.svg"><img src="logos/kagi/mark-light.svg" width="48" height="48" alt="Kagi"></picture></a><br><sub>Kagi</sub></td>
<td align="center" width="140"><a href="logos/keln"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/keln/mark-dark.svg"><img src="logos/keln/mark-light.svg" width="48" height="48" alt="Keln"></picture></a><br><sub>Keln</sub></td>
<td align="center" width="140"><a href="logos/kitani"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/kitani/lockup-dark.svg"><img src="logos/kitani/lockup-light.svg" width="48" height="48" alt="Kitani"></picture></a><br><sub>Kitani</sub></td>
<td align="center" width="140"><a href="logos/kluster"><img src="logos/kluster/mark-light.svg" width="48" height="48" alt="Kluster"></a><br><sub>Kluster</sub></td>
<td align="center" width="140"><a href="logos/koyeb"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/koyeb/mark-dark.svg"><img src="logos/koyeb/mark-light.svg" width="48" height="48" alt="Koyeb"></picture></a><br><sub>Koyeb</sub></td>
<td align="center" width="140"><a href="logos/lambda"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/lambda/mark-dark.svg"><img src="logos/lambda/mark-light.svg" width="48" height="48" alt="Lambda"></picture></a><br><sub>Lambda</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/leptonai"><img src="logos/leptonai/mark-light.svg" width="48" height="48" alt="LeptonAI"></a><br><sub>LeptonAI</sub></td>
<td align="center" width="140"><a href="logos/lithosai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/lithosai/lockup-dark.svg"><img src="logos/lithosai/lockup-light.svg" width="48" height="48" alt="LithosAI"></picture></a><br><sub>LithosAI</sub></td>
<td align="center" width="140"><a href="logos/llmapi"><img src="logos/llmapi/mark-light.svg" width="48" height="48" alt="LLM API"></a><br><sub>LLM API</sub></td>
<td align="center" width="140"><a href="logos/llmgateway"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/llmgateway/mark-dark.svg"><img src="logos/llmgateway/mark-light.svg" width="48" height="48" alt="LLM Gateway"></picture></a><br><sub>LLM Gateway</sub></td>
<td align="center" width="140"><a href="logos/lmstudio"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/lmstudio/mark-dark.svg"><img src="logos/lmstudio/mark-light.svg" width="48" height="48" alt="LM Studio"></picture></a><br><sub>LM Studio</sub></td>
<td align="center" width="140"><a href="logos/lobebase"><img src="logos/lobebase/mark-light.svg" width="48" height="48" alt="LobeBase"></a><br><sub>LobeBase</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/lobehub"><img src="logos/lobehub/mark-light.svg" width="48" height="48" alt="LobeHub"></a><br><sub>LobeHub</sub></td>
<td align="center" width="140"><a href="logos/logits"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/logits/mark-dark.svg"><img src="logos/logits/mark-light.svg" width="48" height="48" alt="Logits"></picture></a><br><sub>Logits</sub></td>
<td align="center" width="140"><a href="logos/lyceum"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/lyceum/lockup-dark.svg"><img src="logos/lyceum/lockup-light.svg" width="48" height="48" alt="Lyceum"></picture></a><br><sub>Lyceum</sub></td>
<td align="center" width="140"><a href="logos/magpie"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/magpie/mark-dark.svg"><img src="logos/magpie/mark-light.svg" width="48" height="48" alt="Magpie"></picture></a><br><sub>Magpie</sub></td>
<td align="center" width="140"><a href="logos/makora"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/makora/lockup-dark.svg"><img src="logos/makora/lockup-light.svg" width="48" height="48" alt="Makora"></picture></a><br><sub>Makora</sub></td>
<td align="center" width="140"><a href="logos/mara"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/mara/lockup-dark.svg"><img src="logos/mara/lockup-light.svg" width="48" height="48" alt="Mara"></picture></a><br><sub>Mara</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/melious"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/melious/lockup-dark.svg"><img src="logos/melious/lockup-light.svg" width="48" height="48" alt="Melious"></picture></a><br><sub>Melious</sub></td>
<td align="center" width="140"><a href="logos/menlo"><img src="logos/menlo/mark-light.svg" width="48" height="48" alt="MENLO (Lucy/Jan-nano)"></a><br><sub>MENLO</sub></td>
<td align="center" width="140"><a href="logos/azure"><img src="logos/azure/mark-light.svg" width="48" height="48" alt="Microsoft Azure"></a><br><sub>Microsoft Azure</sub></td>
<td align="center" width="140"><a href="logos/mixlayer"><img src="logos/mixlayer/mark-light.svg" width="48" height="48" alt="Mixlayer"></a><br><sub>Mixlayer</sub></td>
<td align="center" width="140"><a href="logos/modal"><img src="logos/modal/mark-light.svg" width="48" height="48" alt="Modal"></a><br><sub>Modal</sub></td>
<td align="center" width="140"><a href="logos/modelscope"><img src="logos/modelscope/mark-light.svg" width="48" height="48" alt="ModelScope (魔搭)"></a><br><sub>ModelScope</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/munito-eu"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/munito-eu/mark-dark.svg"><img src="logos/munito-eu/mark-light.svg" width="48" height="48" alt="Munito AI (EU)"></picture></a><br><sub>Munito AI</sub></td>
<td align="center" width="140"><a href="logos/nan"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/nan/wordmark-dark.svg"><img src="logos/nan/wordmark-light.svg" width="48" height="48" alt="NaN"></picture></a><br><sub>NaN</sub></td>
<td align="center" width="140"><a href="logos/nearai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/nearai/mark-dark.svg"><img src="logos/nearai/mark-light.svg" width="48" height="48" alt="NEAR AI Cloud"></picture></a><br><sub>NEAR AI Cloud</sub></td>
<td align="center" width="140"><a href="logos/nebius"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/nebius/mark-dark.svg"><img src="logos/nebius/mark-light.svg" width="48" height="48" alt="Nebius"></picture></a><br><sub>Nebius</sub></td>
<td align="center" width="140"><a href="logos/newapi"><img src="logos/newapi/mark-light.svg" width="48" height="48" alt="New API"></a><br><sub>New API</sub></td>
<td align="center" width="140"><a href="logos/nextbit"><img src="logos/nextbit/mark-light.svg" width="48" height="48" alt="Nextbit"></a><br><sub>Nextbit</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/novita"><img src="logos/novita/mark-light.svg" width="48" height="48" alt="Novita"></a><br><sub>Novita</sub></td>
<td align="center" width="140"><a href="logos/nplcloud"><img src="logos/nplcloud/mark-light.svg" width="48" height="48" alt="NPLCloud"></a><br><sub>NPLCloud</sub></td>
<td align="center" width="140"><a href="logos/oathbreaker"><img src="logos/oathbreaker/mark-light.svg" width="48" height="48" alt="Oathbreaker AI"></a><br><sub>Oathbreaker AI</sub></td>
<td align="center" width="140"><a href="logos/oci"><img src="logos/oci/lockup-light.svg" width="48" height="48" alt="OCI Generative AI"></a><br><sub>OCI Generative AI</sub></td>
<td align="center" width="140"><a href="logos/ollama"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ollama/mark-dark.svg"><img src="logos/ollama/mark-light.svg" width="48" height="48" alt="Ollama"></picture></a><br><sub>Ollama</sub></td>
<td align="center" width="140"><a href="logos/omlx"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/omlx/mark-dark.svg"><img src="logos/omlx/mark-light.svg" width="48" height="48" alt="oMLX"></picture></a><br><sub>oMLX</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/ornn"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ornn/lockup-dark.svg"><img src="logos/ornn/lockup-light.svg" width="48" height="48" alt="Ornn"></picture></a><br><sub>Ornn</sub></td>
<td align="center" width="140"><a href="logos/outerlabs"><img src="logos/outerlabs/mark-light.svg" width="48" height="48" alt="Outer Labs"></a><br><sub>Outer Labs</sub></td>
<td align="center" width="140"><a href="logos/ovhcloud"><img src="logos/ovhcloud/mark-light.svg" width="48" height="48" alt="OVHcloud"></a><br><sub>OVHcloud</sub></td>
<td align="center" width="140"><a href="logos/parasail"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/parasail/mark-dark.svg"><img src="logos/parasail/mark-light.svg" width="48" height="48" alt="Parasail"></picture></a><br><sub>Parasail</sub></td>
<td align="center" width="140"><a href="logos/phala"><img src="logos/phala/mark-light.svg" width="48" height="48" alt="Phala"></a><br><sub>Phala</sub></td>
<td align="center" width="140"><a href="logos/pi"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/pi/mark-dark.svg"><img src="logos/pi/mark-light.svg" width="48" height="48" alt="Pi Agent"></picture></a><br><sub>Pi Agent</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/ppio"><img src="logos/ppio/mark-light.svg" width="48" height="48" alt="PPIO"></a><br><sub>PPIO</sub></td>
<td align="center" width="140"><a href="logos/primalabs"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/primalabs/mark-dark.svg"><img src="logos/primalabs/mark-light.svg" width="48" height="48" alt="PrimaLabs"></picture></a><br><sub>PrimaLabs</sub></td>
<td align="center" width="140"><a href="logos/prime"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/prime/lockup-dark.svg"><img src="logos/prime/lockup-light.svg" width="48" height="48" alt="Prime Inference"></picture></a><br><sub>Prime Inference</sub></td>
<td align="center" width="140"><a href="logos/privatemode-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/privatemode-ai/lockup-dark.svg"><img src="logos/privatemode-ai/lockup-light.svg" width="48" height="48" alt="Privatemode"></picture></a><br><sub>Privatemode</sub></td>
<td align="center" width="140"><a href="logos/qihang-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/qihang-ai/mark-dark.svg"><img src="logos/qihang-ai/mark-light.svg" width="48" height="48" alt="QiHang"></picture></a><br><sub>QiHang</sub></td>
<td align="center" width="140"><a href="logos/qiniu"><img src="logos/qiniu/mark-light.svg" width="48" height="48" alt="Qiniu (七牛云)"></a><br><sub>Qiniu</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/refuseless"><img src="logos/refuseless/mark-light.svg" width="48" height="48" alt="Refuseless"></a><br><sub>Refuseless</sub></td>
<td align="center" width="140"><a href="logos/replicate"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/replicate/mark-dark.svg"><img src="logos/replicate/mark-light.svg" width="48" height="48" alt="Replicate"></picture></a><br><sub>Replicate</sub></td>
<td align="center" width="140"><a href="logos/runpod"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/runpod/mark-dark.svg"><img src="logos/runpod/mark-light.svg" width="48" height="48" alt="RunPod"></picture></a><br><sub>RunPod</sub></td>
<td align="center" width="140"><a href="logos/sail-research"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/sail-research/lockup-dark.svg"><img src="logos/sail-research/lockup-light.svg" width="48" height="48" alt="Sail Research"></picture></a><br><sub>Sail Research</sub></td>
<td align="center" width="140"><a href="logos/sambanova"><img src="logos/sambanova/mark-light.svg" width="48" height="48" alt="SambaNova"></a><br><sub>SambaNova</sub></td>
<td align="center" width="140"><a href="logos/scaleway"><img src="logos/scaleway/mark-light.svg" width="48" height="48" alt="Scaleway"></a><br><sub>Scaleway</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/search1api"><img src="logos/search1api/mark-light.svg" width="48" height="48" alt="Search1API"></a><br><sub>Search1API</sub></td>
<td align="center" width="140"><a href="logos/searchapi"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/searchapi/mark-dark.svg"><img src="logos/searchapi/mark-light.svg" width="48" height="48" alt="SearchApi"></picture></a><br><sub>SearchApi</sub></td>
<td align="center" width="140"><a href="logos/searxng"><img src="logos/searxng/mark-light.svg" width="48" height="48" alt="SearXNG"></a><br><sub>SearXNG</sub></td>
<td align="center" width="140"><a href="logos/siliconcloud"><img src="logos/siliconcloud/mark-light.svg" width="48" height="48" alt="SiliconCloud (SiliconFlow)"></a><br><sub>SiliconCloud</sub></td>
<td align="center" width="140"><a href="logos/snowflake"><img src="logos/snowflake/mark-light.svg" width="48" height="48" alt="Snowflake"></a><br><sub>Snowflake</sub></td>
<td align="center" width="140"><a href="logos/sophnet"><img src="logos/sophnet/mark-light.svg" width="48" height="48" alt="SophNet"></a><br><sub>SophNet</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/speedai"><img src="logos/speedai/mark-light.svg" width="48" height="48" alt="SpeedAI"></a><br><sub>SpeedAI</sub></td>
<td align="center" width="140"><a href="logos/statecloud"><img src="logos/statecloud/mark-light.svg" width="48" height="48" alt="StateCloud (天翼云)"></a><br><sub>StateCloud</sub></td>
<td align="center" width="140"><a href="logos/straico"><img src="logos/straico/mark-light.svg" width="48" height="48" alt="Straico"></a><br><sub>Straico</sub></td>
<td align="center" width="140"><a href="logos/streamlake"><img src="logos/streamlake/mark-light.svg" width="48" height="48" alt="StreamLake"></a><br><sub>StreamLake</sub></td>
<td align="center" width="140"><a href="logos/sub2api"><img src="logos/sub2api/mark-light.svg" width="48" height="48" alt="Sub2API"></a><br><sub>Sub2API</sub></td>
<td align="center" width="140"><a href="logos/submodel"><img src="logos/submodel/mark-light.svg" width="48" height="48" alt="SubModel"></a><br><sub>SubModel</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/targon"><img src="logos/targon/mark-light.svg" width="48" height="48" alt="Targon"></a><br><sub>Targon</sub></td>
<td align="center" width="140"><a href="logos/telnyx"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/telnyx/mark-dark.svg"><img src="logos/telnyx/mark-light.svg" width="48" height="48" alt="Telnyx"></picture></a><br><sub>Telnyx</sub></td>
<td align="center" width="140"><a href="logos/tencentcloud"><img src="logos/tencentcloud/mark-light.svg" width="48" height="48" alt="TencentCloud (腾讯云)"></a><br><sub>TencentCloud</sub></td>
<td align="center" width="140"><a href="logos/tensorx"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/tensorx/lockup-dark.svg"><img src="logos/tensorx/lockup-light.svg" width="48" height="48" alt="TensorX"></picture></a><br><sub>TensorX</sub></td>
<td align="center" width="140"><a href="logos/toapis"><img src="logos/toapis/mark-light.svg" width="48" height="48" alt="ToAPIs"></a><br><sub>ToAPIs</sub></td>
<td align="center" width="140"><a href="logos/together"><img src="logos/together/mark-light.svg" width="48" height="48" alt="together.ai"></a><br><sub>together.ai</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/tokenwatt"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/tokenwatt/mark-dark.svg"><img src="logos/tokenwatt/mark-light.svg" width="48" height="48" alt="TokenWatt"></picture></a><br><sub>TokenWatt</sub></td>
<td align="center" width="140"><a href="logos/typesafeai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/typesafeai/mark-dark.svg"><img src="logos/typesafeai/mark-light.svg" width="48" height="48" alt="TypeSafe AI"></picture></a><br><sub>TypeSafe AI</sub></td>
<td align="center" width="140"><a href="logos/uncensuredai"><img src="logos/uncensuredai/mark-light.svg" width="48" height="48" alt="UncensuredAI"></a><br><sub>UncensuredAI</sub></td>
<td align="center" width="140"><a href="logos/unsloth"><img src="logos/unsloth/mark-light.svg" width="48" height="48" alt="Unsloth"></a><br><sub>Unsloth</sub></td>
<td align="center" width="140"><a href="logos/vertexai"><img src="logos/vertexai/mark-light.svg" width="48" height="48" alt="VertexAI (Google)"></a><br><sub>VertexAI</sub></td>
<td align="center" width="140"><a href="logos/vivgrid"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/vivgrid/lockup-dark.svg"><img src="logos/vivgrid/lockup-light.svg" width="48" height="48" alt="Vivgrid"></picture></a><br><sub>Vivgrid</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/vllm"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/vllm/mark-dark.svg"><img src="logos/vllm/mark-light.svg" width="48" height="48" alt="vLLM"></picture></a><br><sub>vLLM</sub></td>
<td align="center" width="140"><a href="logos/volcengine"><img src="logos/volcengine/mark-light.svg" width="48" height="48" alt="Volcengine (火山引擎)"></a><br><sub>Volcengine</sub></td>
<td align="center" width="140"><a href="logos/wafer"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/wafer/mark-dark.svg"><img src="logos/wafer/mark-light.svg" width="48" height="48" alt="Wafer"></picture></a><br><sub>Wafer</sub></td>
<td align="center" width="140"><a href="logos/wavespeed"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/wavespeed/mark-dark.svg"><img src="logos/wavespeed/mark-light.svg" width="48" height="48" alt="WaveSpeed"></picture></a><br><sub>WaveSpeed</sub></td>
<td align="center" width="140"><a href="logos/workersai"><img src="logos/workersai/mark-light.svg" width="48" height="48" alt="WorkersAI (Cloudflare)"></a><br><sub>WorkersAI</sub></td>
<td align="center" width="140"><a href="logos/worldrouter"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/worldrouter/mark-dark.svg"><img src="logos/worldrouter/mark-light.svg" width="48" height="48" alt="WorldRouter"></picture></a><br><sub>WorldRouter</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/xinference"><img src="logos/xinference/mark-light.svg" width="48" height="48" alt="Xinference"></a><br><sub>Xinference</sub></td>
<td align="center" width="140"><a href="logos/xpay"><img src="logos/xpay/mark-light.svg" width="48" height="48" alt="Xpay"></a><br><sub>Xpay</sub></td>
<td align="center" width="140"><a href="logos/yandex"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/yandex/mark-dark.svg"><img src="logos/yandex/mark-light.svg" width="48" height="48" alt="Yandex"></picture></a><br><sub>Yandex</sub></td>
<td align="center" width="140"><a href="logos/zenmux"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/zenmux/mark-dark.svg"><img src="logos/zenmux/mark-light.svg" width="48" height="48" alt="ZenMux"></picture></a><br><sub>ZenMux</sub></td>
</tr>
</table>

### Gateways (41)

The services that route requests to providers.

<table>
<tr>
<td align="center" width="140"><a href="logos/aimlapi"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/aimlapi/mark-dark.svg"><img src="logos/aimlapi/mark-light.svg" width="48" height="48" alt="AI/ML API"></picture></a><br><sub>AI/ML API</sub></td>
<td align="center" width="140"><a href="logos/aihubmix"><img src="logos/aihubmix/mark-light.svg" width="48" height="48" alt="AiHubMix (推理时代)"></a><br><sub>AiHubMix</sub></td>
<td align="center" width="140"><a href="logos/aixy"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/aixy/mark-dark.svg"><img src="logos/aixy/mark-light.svg" width="48" height="48" alt="Aixy"></picture></a><br><sub>Aixy</sub></td>
<td align="center" width="140"><a href="logos/anonrouter"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/anonrouter/mark-dark.svg"><img src="logos/anonrouter/mark-light.svg" width="48" height="48" alt="AnonRouter"></picture></a><br><sub>AnonRouter</sub></td>
<td align="center" width="140"><a href="logos/auriko"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/auriko/lockup-dark.svg"><img src="logos/auriko/lockup-light.svg" width="48" height="48" alt="Auriko"></picture></a><br><sub>Auriko</sub></td>
<td align="center" width="140"><a href="logos/bothub"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/bothub/lockup-dark.svg"><img src="logos/bothub/lockup-light.svg" width="48" height="48" alt="Bothub"></picture></a><br><sub>Bothub</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/cheapaimodel"><img src="logos/cheapaimodel/mark-light.svg" width="48" height="48" alt="cheapaimodel"></a><br><sub>cheapaimodel</sub></td>
<td align="center" width="140"><a href="logos/cloudflare"><img src="logos/cloudflare/mark-light.svg" width="48" height="48" alt="Cloudflare"></a><br><sub>Cloudflare</sub></td>
<td align="center" width="140"><a href="logos/cloudflare-ai-gateway"><img src="logos/cloudflare-ai-gateway/mark-light.svg" width="48" height="48" alt="Cloudflare AI Gateway"></a><br><sub>Cloudflare AI Gateway</sub></td>
<td align="center" width="140"><a href="logos/crossmodel"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/crossmodel/mark-dark.svg"><img src="logos/crossmodel/mark-light.svg" width="48" height="48" alt="CrossModel"></picture></a><br><sub>CrossModel</sub></td>
<td align="center" width="140"><a href="logos/edenai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/edenai/mark-dark.svg"><img src="logos/edenai/mark-light.svg" width="48" height="48" alt="Eden AI"></picture></a><br><sub>Eden AI</sub></td>
<td align="center" width="140"><a href="logos/fastrouter"><img src="logos/fastrouter/mark-light.svg" width="48" height="48" alt="FastRouter"></a><br><sub>FastRouter</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/freemodel"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/freemodel/mark-dark.svg"><img src="logos/freemodel/mark-light.svg" width="48" height="48" alt="FreeModel"></picture></a><br><sub>FreeModel</sub></td>
<td align="center" width="140"><a href="logos/glama"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/glama/mark-dark.svg"><img src="logos/glama/mark-light.svg" width="48" height="48" alt="Glama"></picture></a><br><sub>Glama</sub></td>
<td align="center" width="140"><a href="logos/helicone"><img src="logos/helicone/mark-light.svg" width="48" height="48" alt="Helicone"></a><br><sub>Helicone</sub></td>
<td align="center" width="140"><a href="logos/hostinger-router"><img src="logos/hostinger-router/mark-light.svg" width="48" height="48" alt="Hostinger Router"></a><br><sub>Hostinger Router</sub></td>
<td align="center" width="140"><a href="logos/hubris"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/hubris/mark-dark.svg"><img src="logos/hubris/mark-light.svg" width="48" height="48" alt="Hubris"></picture></a><br><sub>Hubris</sub></td>
<td align="center" width="140"><a href="logos/impossibl"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/impossibl/mark-dark.svg"><img src="logos/impossibl/mark-light.svg" width="48" height="48" alt="Impossibl"></picture></a><br><sub>Impossibl</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/kong"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/kong/mark-dark.svg"><img src="logos/kong/mark-light.svg" width="48" height="48" alt="Kong"></picture></a><br><sub>Kong</sub></td>
<td align="center" width="140"><a href="logos/korouter"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/korouter/mark-dark.svg"><img src="logos/korouter/mark-light.svg" width="48" height="48" alt="KoRouter"></picture></a><br><sub>KoRouter</sub></td>
<td align="center" width="140"><a href="logos/litellm"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/litellm/mark-dark.svg"><img src="logos/litellm/mark-light.svg" width="48" height="48" alt="LiteLLM"></picture></a><br><sub>LiteLLM</sub></td>
<td align="center" width="140"><a href="logos/lowrouter"><img src="logos/lowrouter/mark-light.svg" width="48" height="48" alt="LowRouter"></a><br><sub>LowRouter</sub></td>
<td align="center" width="140"><a href="logos/manifest"><img src="logos/manifest/mark-light.svg" width="48" height="48" alt="Manifest"></a><br><sub>Manifest</sub></td>
<td align="center" width="140"><a href="logos/martian"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/martian/mark-dark.svg"><img src="logos/martian/mark-light.svg" width="48" height="48" alt="Martian"></picture></a><br><sub>Martian</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/notdiamond"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/notdiamond/mark-dark.svg"><img src="logos/notdiamond/mark-light.svg" width="48" height="48" alt="Not Diamond"></picture></a><br><sub>Not Diamond</sub></td>
<td align="center" width="140"><a href="logos/openrouter"><img src="logos/openrouter/mark-light.svg" width="48" height="48" alt="OpenRouter"></a><br><sub>OpenRouter</sub></td>
<td align="center" width="140"><a href="logos/opper"><img src="logos/opper/mark-light.svg" width="48" height="48" alt="Opper"></a><br><sub>Opper</sub></td>
<td align="center" width="140"><a href="logos/poe"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/poe/mark-dark.svg"><img src="logos/poe/mark-light.svg" width="48" height="48" alt="Poe"></picture></a><br><sub>Poe</sub></td>
<td align="center" width="140"><a href="logos/rayline"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/rayline/lockup-dark.svg"><img src="logos/rayline/lockup-light.svg" width="48" height="48" alt="Rayline"></picture></a><br><sub>Rayline</sub></td>
<td align="center" width="140"><a href="logos/requesty"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/requesty/mark-dark.svg"><img src="logos/requesty/mark-light.svg" width="48" height="48" alt="Requesty"></picture></a><br><sub>Requesty</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/respan"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/respan/lockup-dark.svg"><img src="logos/respan/lockup-light.svg" width="48" height="48" alt="Respan"></picture></a><br><sub>Respan</sub></td>
<td align="center" width="140"><a href="logos/steadyrouter"><img src="logos/steadyrouter/mark-light.svg" width="48" height="48" alt="SteadyRouter"></a><br><sub>SteadyRouter</sub></td>
<td align="center" width="140"><a href="logos/synthorai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/synthorai/mark-dark.svg"><img src="logos/synthorai/mark-light.svg" width="48" height="48" alt="Synthorai"></picture></a><br><sub>Synthorai</sub></td>
<td align="center" width="140"><a href="logos/teapot-router"><img src="logos/teapot-router/mark-light.svg" width="48" height="48" alt="Teapot Router"></a><br><sub>Teapot Router</sub></td>
<td align="center" width="140"><a href="logos/truefoundry"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/truefoundry/mark-dark.svg"><img src="logos/truefoundry/mark-light.svg" width="48" height="48" alt="TrueFoundry"></picture></a><br><sub>TrueFoundry</sub></td>
<td align="center" width="140"><a href="logos/trustedrouter"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/trustedrouter/mark-dark.svg"><img src="logos/trustedrouter/mark-light.svg" width="48" height="48" alt="TrustedRouter"></picture></a><br><sub>TrustedRouter</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/uplinkswitch"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/uplinkswitch/mark-dark.svg"><img src="logos/uplinkswitch/mark-light.svg" width="48" height="48" alt="UplinkSwitch"></picture></a><br><sub>UplinkSwitch</sub></td>
<td align="center" width="140"><a href="logos/vercel"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/vercel/mark-dark.svg"><img src="logos/vercel/mark-light.svg" width="48" height="48" alt="Vercel"></picture></a><br><sub>Vercel</sub></td>
<td align="center" width="140"><a href="logos/wally"><img src="logos/wally/mark-light.svg" width="48" height="48" alt="Wally"></a><br><sub>Wally</sub></td>
<td align="center" width="140"><a href="logos/weflayr"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/weflayr/mark-dark.svg"><img src="logos/weflayr/mark-light.svg" width="48" height="48" alt="Weflayr"></picture></a><br><sub>Weflayr</sub></td>
<td align="center" width="140"><a href="logos/zeldoc"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/zeldoc/mark-dark.svg"><img src="logos/zeldoc/mark-light.svg" width="48" height="48" alt="Zeldoc"></picture></a><br><sub>Zeldoc</sub></td>
</tr>
</table>

### Models (75)

Model families with a logo of their own.

<table>
<tr>
<td align="center" width="140"><a href="logos/ace"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ace/mark-dark.svg"><img src="logos/ace/mark-light.svg" width="48" height="48" alt="ACE"></picture></a><br><sub>ACE</sub></td>
<td align="center" width="140"><a href="logos/ai2"><img src="logos/ai2/mark-light.svg" width="48" height="48" alt="Ai2"></a><br><sub>Ai2</sub></td>
<td align="center" width="140"><a href="logos/ai21"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ai21/mark-dark.svg"><img src="logos/ai21/mark-light.svg" width="48" height="48" alt="Ai21Labs (Jamba)"></picture></a><br><sub>Ai21Labs</sub></td>
<td align="center" width="140"><a href="logos/aionlabs"><img src="logos/aionlabs/mark-light.svg" width="48" height="48" alt="AionLabs"></a><br><sub>AionLabs</sub></td>
<td align="center" width="140"><a href="logos/arcee"><img src="logos/arcee/mark-light.svg" width="48" height="48" alt="Arcee"></a><br><sub>Arcee</sub></td>
<td align="center" width="140"><a href="logos/assemblyai"><img src="logos/assemblyai/mark-light.svg" width="48" height="48" alt="AssemblyAI"></a><br><sub>AssemblyAI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/aya"><img src="logos/aya/mark-light.svg" width="48" height="48" alt="Aya (Cohere)"></a><br><sub>Aya</sub></td>
<td align="center" width="140"><a href="logos/baai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/baai/mark-dark.svg"><img src="logos/baai/mark-light.svg" width="48" height="48" alt="BAAI (智源研究院)"></picture></a><br><sub>BAAI</sub></td>
<td align="center" width="140"><a href="logos/baichuan"><img src="logos/baichuan/mark-light.svg" width="48" height="48" alt="Baichuan (百川)"></a><br><sub>Baichuan</sub></td>
<td align="center" width="140"><a href="logos/bilibiliindex"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/bilibiliindex/mark-dark.svg"><img src="logos/bilibiliindex/mark-light.svg" width="48" height="48" alt="Bilibili Index (Index Team)"></picture></a><br><sub>Bilibili Index</sub></td>
<td align="center" width="140"><a href="logos/chatglm"><img src="logos/chatglm/mark-light.svg" width="48" height="48" alt="ChatGLM (智谱)"></a><br><sub>ChatGLM</sub></td>
<td align="center" width="140"><a href="logos/claude"><img src="logos/claude/mark-light.svg" width="48" height="48" alt="Claude"></a><br><sub>Claude</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/codegeex"><img src="logos/codegeex/mark-light.svg" width="48" height="48" alt="CodeGeeX"></a><br><sub>CodeGeeX</sub></td>
<td align="center" width="140"><a href="logos/codex"><img src="logos/codex/mark-light.svg" width="48" height="48" alt="Codex (OpenAI)"></a><br><sub>Codex</sub></td>
<td align="center" width="140"><a href="logos/cogvideo"><img src="logos/cogvideo/mark-light.svg" width="48" height="48" alt="CogVideo"></a><br><sub>CogVideo</sub></td>
<td align="center" width="140"><a href="logos/cogview"><img src="logos/cogview/mark-light.svg" width="48" height="48" alt="CogView"></a><br><sub>CogView</sub></td>
<td align="center" width="140"><a href="logos/commanda"><img src="logos/commanda/mark-light.svg" width="48" height="48" alt="CommandA (Cohere)"></a><br><sub>CommandA</sub></td>
<td align="center" width="140"><a href="logos/dalle"><img src="logos/dalle/mark-light.svg" width="48" height="48" alt="DALL·E (OpenAI)"></a><br><sub>DALL·E</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/dbrx"><img src="logos/dbrx/mark-light.svg" width="48" height="48" alt="DBRX (Databricks)"></a><br><sub>DBRX</sub></td>
<td align="center" width="140"><a href="logos/deepcogito"><img src="logos/deepcogito/mark-light.svg" width="48" height="48" alt="Deep Cogito"></a><br><sub>Deep Cogito</sub></td>
<td align="center" width="140"><a href="logos/deepseek"><img src="logos/deepseek/mark-light.svg" width="48" height="48" alt="DeepSeek"></a><br><sub>DeepSeek</sub></td>
<td align="center" width="140"><a href="logos/dolphin"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/dolphin/mark-dark.svg"><img src="logos/dolphin/mark-light.svg" width="48" height="48" alt="Dolphin (dphnAI)"></picture></a><br><sub>Dolphin</sub></td>
<td align="center" width="140"><a href="logos/dotsstudio"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/dotsstudio/mark-dark.svg"><img src="logos/dotsstudio/mark-light.svg" width="48" height="48" alt="Dots Studio"></picture></a><br><sub>Dots Studio</sub></td>
<td align="center" width="140"><a href="logos/doubao"><img src="logos/doubao/mark-light.svg" width="48" height="48" alt="Doubao (豆包)"></a><br><sub>Doubao</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/elevenlabs"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/elevenlabs/mark-dark.svg"><img src="logos/elevenlabs/mark-light.svg" width="48" height="48" alt="ElevenLabs"></picture></a><br><sub>ElevenLabs</sub></td>
<td align="center" width="140"><a href="logos/essentialai"><img src="logos/essentialai/mark-light.svg" width="48" height="48" alt="Essential AI"></a><br><sub>Essential AI</sub></td>
<td align="center" width="140"><a href="logos/fishaudio"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/fishaudio/mark-dark.svg"><img src="logos/fishaudio/mark-light.svg" width="48" height="48" alt="FishAudio (Bert)"></picture></a><br><sub>FishAudio</sub></td>
<td align="center" width="140"><a href="logos/flux"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/flux/mark-dark.svg"><img src="logos/flux/mark-light.svg" width="48" height="48" alt="Flux (black forest labs)"></picture></a><br><sub>Flux</sub></td>
<td align="center" width="140"><a href="logos/gemini"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/gemini/mark-dark.svg"><img src="logos/gemini/mark-light.svg" width="48" height="48" alt="Gemini (Google)"></picture></a><br><sub>Gemini</sub></td>
<td align="center" width="140"><a href="logos/gemma"><img src="logos/gemma/mark-light.svg" width="48" height="48" alt="Gemma (Google)"></a><br><sub>Gemma</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/glmv"><img src="logos/glmv/mark-light.svg" width="48" height="48" alt="GLM-V"></a><br><sub>GLM-V</sub></td>
<td align="center" width="140"><a href="logos/grok"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/grok/mark-dark.svg"><img src="logos/grok/mark-light.svg" width="48" height="48" alt="Grok (xAI)"></picture></a><br><sub>Grok</sub></td>
<td align="center" width="140"><a href="logos/happyhorse"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/happyhorse/mark-dark.svg"><img src="logos/happyhorse/mark-light.svg" width="48" height="48" alt="HappyHorse"></picture></a><br><sub>HappyHorse</sub></td>
<td align="center" width="140"><a href="logos/hunyuan"><img src="logos/hunyuan/mark-light.svg" width="48" height="48" alt="Hunyuan (腾讯混元)"></a><br><sub>Hunyuan</sub></td>
<td align="center" width="140"><a href="logos/inception"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/inception/mark-dark.svg"><img src="logos/inception/mark-light.svg" width="48" height="48" alt="Inception Labs"></picture></a><br><sub>Inception Labs</sub></td>
<td align="center" width="140"><a href="logos/inflection"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/inflection/mark-dark.svg"><img src="logos/inflection/mark-light.svg" width="48" height="48" alt="Inflection"></picture></a><br><sub>Inflection</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/kimi"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/kimi/mark-dark.svg"><img src="logos/kimi/mark-light.svg" width="48" height="48" alt="Kimi"></picture></a><br><sub>Kimi</sub></td>
<td align="center" width="140"><a href="logos/kolors"><img src="logos/kolors/mark-light.svg" width="48" height="48" alt="Kolors (快手可图)"></a><br><sub>Kolors</sub></td>
<td align="center" width="140"><a href="logos/kwaikat"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/kwaikat/mark-dark.svg"><img src="logos/kwaikat/mark-light.svg" width="48" height="48" alt="KwaiKAT (KAT-Coder)"></picture></a><br><sub>KwaiKAT</sub></td>
<td align="center" width="140"><a href="logos/kwaipilot"><img src="logos/kwaipilot/mark-light.svg" width="48" height="48" alt="Kwaipilot"></a><br><sub>Kwaipilot</sub></td>
<td align="center" width="140"><a href="logos/ling"><img src="logos/ling/mark-light.svg" width="48" height="48" alt="Ling (百灵)"></a><br><sub>Ling</sub></td>
<td align="center" width="140"><a href="logos/liquid"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/liquid/mark-dark.svg"><img src="logos/liquid/mark-light.svg" width="48" height="48" alt="Liquid"></picture></a><br><sub>Liquid</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/llava"><img src="logos/llava/mark-light.svg" width="48" height="48" alt="LLaVA"></a><br><sub>LLaVA</sub></td>
<td align="center" width="140"><a href="logos/longcat"><img src="logos/longcat/mark-light.svg" width="48" height="48" alt="LongCat"></a><br><sub>LongCat</sub></td>
<td align="center" width="140"><a href="logos/magic"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/magic/mark-dark.svg"><img src="logos/magic/mark-light.svg" width="48" height="48" alt="Magic"></picture></a><br><sub>Magic</sub></td>
<td align="center" width="140"><a href="logos/meshy"><img src="logos/meshy/mark-light.svg" width="48" height="48" alt="Meshy"></a><br><sub>Meshy</sub></td>
<td align="center" width="140"><a href="logos/minimax"><img src="logos/minimax/mark-light.svg" width="48" height="48" alt="Minimax"></a><br><sub>Minimax</sub></td>
<td align="center" width="140"><a href="logos/mistral"><img src="logos/mistral/mark-light.svg" width="48" height="48" alt="Mistral"></a><br><sub>Mistral</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/morph"><img src="logos/morph/mark-light.svg" width="48" height="48" alt="Morph"></a><br><sub>Morph</sub></td>
<td align="center" width="140"><a href="logos/muse"><img src="logos/muse/mark-light.svg" width="48" height="48" alt="Muse (Meta)"></a><br><sub>Muse</sub></td>
<td align="center" width="140"><a href="logos/nanobanana"><img src="logos/nanobanana/mark-light.svg" width="48" height="48" alt="Nano Banana (Google)"></a><br><sub>Nano Banana</sub></td>
<td align="center" width="140"><a href="logos/nova"><img src="logos/nova/mark-light.svg" width="48" height="48" alt="Nova (AWS)"></a><br><sub>Nova</sub></td>
<td align="center" width="140"><a href="logos/openchat"><img src="logos/openchat/mark-light.svg" width="48" height="48" alt="OpenChat"></a><br><sub>OpenChat</sub></td>
<td align="center" width="140"><a href="logos/palm"><img src="logos/palm/mark-light.svg" width="48" height="48" alt="PaLM (Google)"></a><br><sub>PaLM</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/perceptron"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/perceptron/mark-dark.svg"><img src="logos/perceptron/mark-light.svg" width="48" height="48" alt="Perceptron"></picture></a><br><sub>Perceptron</sub></td>
<td align="center" width="140"><a href="logos/phind"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/phind/mark-dark.svg"><img src="logos/phind/mark-light.svg" width="48" height="48" alt="Phind"></picture></a><br><sub>Phind</sub></td>
<td align="center" width="140"><a href="logos/poolside"><img src="logos/poolside/mark-light.svg" width="48" height="48" alt="Poolside"></a><br><sub>Poolside</sub></td>
<td align="center" width="140"><a href="logos/prunaai"><img src="logos/prunaai/mark-light.svg" width="48" height="48" alt="Pruna AI"></a><br><sub>Pruna AI</sub></td>
<td align="center" width="140"><a href="logos/qwen"><img src="logos/qwen/mark-light.svg" width="48" height="48" alt="Qwen (千问)"></a><br><sub>Qwen</sub></td>
<td align="center" width="140"><a href="logos/reka"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/reka/mark-dark.svg"><img src="logos/reka/mark-light.svg" width="48" height="48" alt="Reka"></picture></a><br><sub>Reka</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/relace"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/relace/mark-dark.svg"><img src="logos/relace/mark-light.svg" width="48" height="48" alt="Relace"></picture></a><br><sub>Relace</sub></td>
<td align="center" width="140"><a href="logos/reve"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/reve/mark-dark.svg"><img src="logos/reve/mark-light.svg" width="48" height="48" alt="Reve"></picture></a><br><sub>Reve</sub></td>
<td align="center" width="140"><a href="logos/rwkv"><img src="logos/rwkv/mark-light.svg" width="48" height="48" alt="RWKV"></a><br><sub>RWKV</sub></td>
<td align="center" width="140"><a href="logos/sakana"><img src="logos/sakana/mark-light.svg" width="48" height="48" alt="Sakana"></a><br><sub>Sakana</sub></td>
<td align="center" width="140"><a href="logos/sensenova"><img src="logos/sensenova/mark-light.svg" width="48" height="48" alt="SenseNova (商汤)"></a><br><sub>SenseNova</sub></td>
<td align="center" width="140"><a href="logos/skywork"><img src="logos/skywork/mark-light.svg" width="48" height="48" alt="Skywork (天工)"></a><br><sub>Skywork</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/sora"><img src="logos/sora/mark-light.svg" width="48" height="48" alt="Sora (OpenAI)"></a><br><sub>Sora</sub></td>
<td align="center" width="140"><a href="logos/spark"><img src="logos/spark/mark-light.svg" width="48" height="48" alt="Spark (讯飞星火)"></a><br><sub>Spark</sub></td>
<td align="center" width="140"><a href="logos/stepfun"><img src="logos/stepfun/mark-light.svg" width="48" height="48" alt="Stepfun (阶跃星辰)"></a><br><sub>Stepfun</sub></td>
<td align="center" width="140"><a href="logos/unionalpha"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/unionalpha/mark-dark.svg"><img src="logos/unionalpha/mark-light.svg" width="48" height="48" alt="Union Alpha"></picture></a><br><sub>Union Alpha</sub></td>
<td align="center" width="140"><a href="logos/voyage"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/voyage/mark-dark.svg"><img src="logos/voyage/mark-light.svg" width="48" height="48" alt="Voyage"></picture></a><br><sub>Voyage</sub></td>
<td align="center" width="140"><a href="logos/wenxin"><img src="logos/wenxin/mark-light.svg" width="48" height="48" alt="Wenxin (文心)"></a><br><sub>Wenxin</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/xiaomimimo"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/xiaomimimo/mark-dark.svg"><img src="logos/xiaomimimo/mark-light.svg" width="48" height="48" alt="Xiaomi MiMo"></picture></a><br><sub>Xiaomi MiMo</sub></td>
<td align="center" width="140"><a href="logos/xuanyuan"><img src="logos/xuanyuan/mark-light.svg" width="48" height="48" alt="Xuanyuan (度小满轩辕)"></a><br><sub>Xuanyuan</sub></td>
<td align="center" width="140"><a href="logos/yi"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/yi/mark-dark.svg"><img src="logos/yi/mark-light.svg" width="48" height="48" alt="Yi (零一万物)"></picture></a><br><sub>Yi</sub></td>
</tr>
</table>

### Agents (28)

Coding and general agents.

<table>
<tr>
<td align="center" width="140"><a href="logos/amp"><img src="logos/amp/mark-light.svg" width="48" height="48" alt="Amp"></a><br><sub>Amp</sub></td>
<td align="center" width="140"><a href="logos/antigravity"><img src="logos/antigravity/mark-light.svg" width="48" height="48" alt="Antigravity (Google)"></a><br><sub>Antigravity</sub></td>
<td align="center" width="140"><a href="logos/claudecode"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/claudecode/mark-dark.svg"><img src="logos/claudecode/mark-light.svg" width="48" height="48" alt="Claude Code"></picture></a><br><sub>Claude Code</sub></td>
<td align="center" width="140"><a href="logos/cline"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/cline/mark-dark.svg"><img src="logos/cline/mark-light.svg" width="48" height="48" alt="Cline"></picture></a><br><sub>Cline</sub></td>
<td align="center" width="140"><a href="logos/codebuddy"><img src="logos/codebuddy/mark-light.svg" width="48" height="48" alt="CodeBuddy"></a><br><sub>CodeBuddy</sub></td>
<td align="center" width="140"><a href="logos/codeflicker"><img src="logos/codeflicker/mark-light.svg" width="48" height="48" alt="CodeFlicker"></a><br><sub>CodeFlicker</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/commandcode"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/commandcode/mark-dark.svg"><img src="logos/commandcode/mark-light.svg" width="48" height="48" alt="Command Code"></picture></a><br><sub>Command Code</sub></td>
<td align="center" width="140"><a href="logos/cursor"><img src="logos/cursor/mark-light.svg" width="48" height="48" alt="Cursor"></a><br><sub>Cursor</sub></td>
<td align="center" width="140"><a href="logos/devin"><img src="logos/devin/mark-light.svg" width="48" height="48" alt="Devin"></a><br><sub>Devin</sub></td>
<td align="center" width="140"><a href="logos/geminicli"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/geminicli/mark-dark.svg"><img src="logos/geminicli/mark-light.svg" width="48" height="48" alt="Gemini CLI"></picture></a><br><sub>Gemini CLI</sub></td>
<td align="center" width="140"><a href="logos/githubcopilot"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/githubcopilot/mark-dark.svg"><img src="logos/githubcopilot/mark-light.svg" width="48" height="48" alt="Github Copilot"></picture></a><br><sub>Github Copilot</sub></td>
<td align="center" width="140"><a href="logos/goose"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/goose/mark-dark.svg"><img src="logos/goose/mark-light.svg" width="48" height="48" alt="Goose (codename)"></picture></a><br><sub>Goose</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/hermesagent"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/hermesagent/mark-dark.svg"><img src="logos/hermesagent/mark-light.svg" width="48" height="48" alt="Hermes Agent"></picture></a><br><sub>Hermes Agent</sub></td>
<td align="center" width="140"><a href="logos/junie"><img src="logos/junie/mark-light.svg" width="48" height="48" alt="Junie"></a><br><sub>Junie</sub></td>
<td align="center" width="140"><a href="logos/kilocode"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/kilocode/mark-dark.svg"><img src="logos/kilocode/mark-light.svg" width="48" height="48" alt="Kilo Code"></picture></a><br><sub>Kilo Code</sub></td>
<td align="center" width="140"><a href="logos/kiro"><img src="logos/kiro/mark-light.svg" width="48" height="48" alt="Kiro"></a><br><sub>Kiro</sub></td>
<td align="center" width="140"><a href="logos/manus"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/manus/mark-dark.svg"><img src="logos/manus/mark-light.svg" width="48" height="48" alt="Manus"></picture></a><br><sub>Manus</sub></td>
<td align="center" width="140"><a href="logos/copilot"><img src="logos/copilot/mark-light.svg" width="48" height="48" alt="Microsoft Copilot"></a><br><sub>Microsoft Copilot</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/nodecode"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/nodecode/mark-dark.svg"><img src="logos/nodecode/mark-light.svg" width="48" height="48" alt="Nodecode"></picture></a><br><sub>Nodecode</sub></td>
<td align="center" width="140"><a href="logos/openclaw"><img src="logos/openclaw/mark-light.svg" width="48" height="48" alt="OpenClaw (MoltBot/ClawdBot)"></a><br><sub>OpenClaw</sub></td>
<td align="center" width="140"><a href="logos/opencode"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/opencode/mark-dark.svg"><img src="logos/opencode/mark-light.svg" width="48" height="48" alt="opencode"></picture></a><br><sub>opencode</sub></td>
<td align="center" width="140"><a href="logos/openhands"><img src="logos/openhands/mark-light.svg" width="48" height="48" alt="OpenHands"></a><br><sub>OpenHands</sub></td>
<td align="center" width="140"><a href="logos/qoder"><img src="logos/qoder/mark-light.svg" width="48" height="48" alt="Qoder"></a><br><sub>Qoder</sub></td>
<td align="center" width="140"><a href="logos/roocode"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/roocode/mark-dark.svg"><img src="logos/roocode/mark-light.svg" width="48" height="48" alt="RooCode"></picture></a><br><sub>RooCode</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/superbot-gg"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/superbot-gg/mark-dark.svg"><img src="logos/superbot-gg/mark-light.svg" width="48" height="48" alt="superbot"></picture></a><br><sub>superbot</sub></td>
<td align="center" width="140"><a href="logos/trae"><img src="logos/trae/mark-light.svg" width="48" height="48" alt="TRAE"></a><br><sub>TRAE</sub></td>
<td align="center" width="140"><a href="logos/windsurf"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/windsurf/mark-dark.svg"><img src="logos/windsurf/mark-light.svg" width="48" height="48" alt="Windsurf"></picture></a><br><sub>Windsurf</sub></td>
<td align="center" width="140"><a href="logos/zencoder"><img src="logos/zencoder/mark-light.svg" width="48" height="48" alt="Zencoder"></a><br><sub>Zencoder</sub></td>
</tr>
</table>

### Apps and tools (107)

Products and libraries built on models.

<table>
<tr>
<td align="center" width="140"><a href="logos/elevenx"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/elevenx/mark-dark.svg"><img src="logos/elevenx/mark-light.svg" width="48" height="48" alt="11x"></picture></a><br><sub>11x</sub></td>
<td align="center" width="140"><a href="logos/agui"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/agui/mark-dark.svg"><img src="logos/agui/mark-light.svg" width="48" height="48" alt="AG-UI"></picture></a><br><sub>AG-UI</sub></td>
<td align="center" width="140"><a href="logos/agnesai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/agnesai/mark-dark.svg"><img src="logos/agnesai/mark-light.svg" width="48" height="48" alt="Agnes AI"></picture></a><br><sub>Agnes AI</sub></td>
<td align="center" width="140"><a href="logos/airjelly"><img src="logos/airjelly/mark-light.svg" width="48" height="48" alt="AirJelly"></a><br><sub>AirJelly</sub></td>
<td align="center" width="140"><a href="logos/apple-intelligence"><img src="logos/apple-intelligence/mark-light.svg" width="48" height="48" alt="Apple Intelligence"></a><br><sub>Apple Intelligence</sub></td>
<td align="center" width="140"><a href="logos/artificial-analysis"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/artificial-analysis/mark-dark.svg"><img src="logos/artificial-analysis/mark-light.svg" width="48" height="48" alt="Artificial Analysis"></picture></a><br><sub>Artificial Analysis</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/askverdict"><img src="logos/askverdict/mark-light.svg" width="48" height="48" alt="AskVerdict"></a><br><sub>AskVerdict</sub></td>
<td align="center" width="140"><a href="logos/atria"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/atria/lockup-dark.svg"><img src="logos/atria/lockup-light.svg" width="48" height="48" alt="Atria"></picture></a><br><sub>Atria</sub></td>
<td align="center" width="140"><a href="logos/automatic"><img src="logos/automatic/mark-light.svg" width="48" height="48" alt="Automatic1111 (SD Webui)"></a><br><sub>Automatic1111</sub></td>
<td align="center" width="140"><a href="logos/celestoai"><img src="logos/celestoai/mark-light.svg" width="48" height="48" alt="CelestoAI"></a><br><sub>CelestoAI</sub></td>
<td align="center" width="140"><a href="logos/character-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/character-ai/lockup-dark.svg"><img src="logos/character-ai/lockup-light.svg" width="48" height="48" alt="Character.AI"></picture></a><br><sub>Character.AI</sub></td>
<td align="center" width="140"><a href="logos/cherrystudio"><img src="logos/cherrystudio/mark-light.svg" width="48" height="48" alt="Cherry Studio"></a><br><sub>Cherry Studio</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/clipdrop"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/clipdrop/mark-dark.svg"><img src="logos/clipdrop/mark-light.svg" width="48" height="48" alt="Clipdrop"></picture></a><br><sub>Clipdrop</sub></td>
<td align="center" width="140"><a href="logos/comfyui"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/comfyui/mark-dark.svg"><img src="logos/comfyui/mark-light.svg" width="48" height="48" alt="ComfyUI"></picture></a><br><sub>ComfyUI</sub></td>
<td align="center" width="140"><a href="logos/copilotkit"><img src="logos/copilotkit/mark-light.svg" width="48" height="48" alt="CopilotKit"></a><br><sub>CopilotKit</sub></td>
<td align="center" width="140"><a href="logos/coqui"><img src="logos/coqui/mark-light.svg" width="48" height="48" alt="Coqui"></a><br><sub>Coqui</sub></td>
<td align="center" width="140"><a href="logos/coze"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/coze/mark-dark.svg"><img src="logos/coze/mark-light.svg" width="48" height="48" alt="Coze"></picture></a><br><sub>Coze</sub></td>
<td align="center" width="140"><a href="logos/crewai"><img src="logos/crewai/mark-light.svg" width="48" height="48" alt="CrewAI"></a><br><sub>CrewAI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/deepai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/deepai/mark-dark.svg"><img src="logos/deepai/mark-light.svg" width="48" height="48" alt="DeepAI"></picture></a><br><sub>DeepAI</sub></td>
<td align="center" width="140"><a href="logos/deepl"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/deepl/mark-dark.svg"><img src="logos/deepl/mark-light.svg" width="48" height="48" alt="DeepL"></picture></a><br><sub>DeepL</sub></td>
<td align="center" width="140"><a href="logos/dify"><img src="logos/dify/mark-light.svg" width="48" height="48" alt="Dify"></a><br><sub>Dify</sub></td>
<td align="center" width="140"><a href="logos/doc2x"><img src="logos/doc2x/mark-light.svg" width="48" height="48" alt="Doc2X"></a><br><sub>Doc2X</sub></td>
<td align="center" width="140"><a href="logos/dreammachine"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/dreammachine/mark-dark.svg"><img src="logos/dreammachine/mark-light.svg" width="48" height="48" alt="DreamMachine (Luma)"></picture></a><br><sub>DreamMachine</sub></td>
<td align="center" width="140"><a href="logos/fastgpt"><img src="logos/fastgpt/mark-light.svg" width="48" height="48" alt="FastGPT"></a><br><sub>FastGPT</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/firecrawl"><img src="logos/firecrawl/mark-light.svg" width="48" height="48" alt="Firecrawl"></a><br><sub>Firecrawl</sub></td>
<td align="center" width="140"><a href="logos/adobefirefly"><img src="logos/adobefirefly/mark-light.svg" width="48" height="48" alt="Firefly (Adobe)"></a><br><sub>Firefly</sub></td>
<td align="center" width="140"><a href="logos/flora"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/flora/mark-dark.svg"><img src="logos/flora/mark-light.svg" width="48" height="48" alt="Flora"></picture></a><br><sub>Flora</sub></td>
<td align="center" width="140"><a href="logos/flowith"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/flowith/mark-dark.svg"><img src="logos/flowith/mark-light.svg" width="48" height="48" alt="Flowith"></picture></a><br><sub>Flowith</sub></td>
<td align="center" width="140"><a href="logos/ghast"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ghast/mark-dark.svg"><img src="logos/ghast/mark-light.svg" width="48" height="48" alt="Ghast"></picture></a><br><sub>Ghast</sub></td>
<td align="center" width="140"><a href="logos/gitlab"><img src="logos/gitlab/mark-light.svg" width="48" height="48" alt="GitLab Duo"></a><br><sub>GitLab Duo</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/glif"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/glif/mark-dark.svg"><img src="logos/glif/mark-light.svg" width="48" height="48" alt="Glif"></picture></a><br><sub>Glif</sub></td>
<td align="center" width="140"><a href="logos/gradio"><img src="logos/gradio/mark-light.svg" width="48" height="48" alt="Gradio"></a><br><sub>Gradio</sub></td>
<td align="center" width="140"><a href="logos/greptile"><img src="logos/greptile/mark-light.svg" width="48" height="48" alt="Greptile"></a><br><sub>Greptile</sub></td>
<td align="center" width="140"><a href="logos/grokbot"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/grokbot/mark-dark.svg"><img src="logos/grokbot/mark-light.svg" width="48" height="48" alt="Grok Bot"></picture></a><br><sub>Grok Bot</sub></td>
<td align="center" width="140"><a href="logos/hailuo"><img src="logos/hailuo/mark-light.svg" width="48" height="48" alt="Hailuo (海螺)"></a><br><sub>Hailuo</sub></td>
<td align="center" width="140"><a href="logos/haiper"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/haiper/mark-dark.svg"><img src="logos/haiper/mark-light.svg" width="48" height="48" alt="Haiper"></picture></a><br><sub>Haiper</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/hedra"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/hedra/mark-dark.svg"><img src="logos/hedra/mark-light.svg" width="48" height="48" alt="Hedra"></picture></a><br><sub>Hedra</sub></td>
<td align="center" width="140"><a href="logos/heygen"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/heygen/lockup-dark.svg"><img src="logos/heygen/lockup-light.svg" width="48" height="48" alt="HeyGen"></picture></a><br><sub>HeyGen</sub></td>
<td align="center" width="140"><a href="logos/ideogram"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/ideogram/mark-dark.svg"><img src="logos/ideogram/mark-light.svg" width="48" height="48" alt="Ideogram"></picture></a><br><sub>Ideogram</sub></td>
<td align="center" width="140"><a href="logos/jimeng"><img src="logos/jimeng/mark-light.svg" width="48" height="48" alt="Jimeng (即梦)"></a><br><sub>Jimeng</sub></td>
<td align="center" width="140"><a href="logos/kimi"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/kimi/mark-dark.svg"><img src="logos/kimi/mark-light.svg" width="48" height="48" alt="Kimi"></picture></a><br><sub>Kimi</sub></td>
<td align="center" width="140"><a href="logos/kling"><img src="logos/kling/mark-light.svg" width="48" height="48" alt="Kling (可灵)"></a><br><sub>Kling</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/klokintegration"><img src="logos/klokintegration/lockup-light.svg" width="48" height="48" alt="klokintegration.se"></a><br><sub>klokintegration.se</sub></td>
<td align="center" width="140"><a href="logos/krea"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/krea/mark-dark.svg"><img src="logos/krea/mark-light.svg" width="48" height="48" alt="Krea"></picture></a><br><sub>Krea</sub></td>
<td align="center" width="140"><a href="logos/langchain"><img src="logos/langchain/mark-light.svg" width="48" height="48" alt="LangChain"></a><br><sub>LangChain</sub></td>
<td align="center" width="140"><a href="logos/langfuse"><img src="logos/langfuse/mark-light.svg" width="48" height="48" alt="Langfuse"></a><br><sub>Langfuse</sub></td>
<td align="center" width="140"><a href="logos/langgraph"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/langgraph/mark-dark.svg"><img src="logos/langgraph/mark-light.svg" width="48" height="48" alt="LangGraph (LangChain)"></picture></a><br><sub>LangGraph</sub></td>
<td align="center" width="140"><a href="logos/langsmith"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/langsmith/mark-dark.svg"><img src="logos/langsmith/mark-light.svg" width="48" height="48" alt="LangSmith (LangChain)"></picture></a><br><sub>LangSmith</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/lightricks"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/lightricks/mark-dark.svg"><img src="logos/lightricks/mark-light.svg" width="48" height="48" alt="Lightricks"></picture></a><br><sub>Lightricks</sub></td>
<td align="center" width="140"><a href="logos/livekit"><img src="logos/livekit/mark-light.svg" width="48" height="48" alt="LiveKit"></a><br><sub>LiveKit</sub></td>
<td align="center" width="140"><a href="logos/llamacpp"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/llamacpp/mark-dark.svg"><img src="logos/llamacpp/mark-light.svg" width="48" height="48" alt="llama.cpp"></picture></a><br><sub>llama.cpp</sub></td>
<td align="center" width="140"><a href="logos/llamaindex"><img src="logos/llamaindex/mark-light.svg" width="48" height="48" alt="LlamaIndex"></a><br><sub>LlamaIndex</sub></td>
<td align="center" width="140"><a href="logos/lobot"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/lobot/mark-dark.svg"><img src="logos/lobot/mark-light.svg" width="48" height="48" alt="Lobot"></picture></a><br><sub>Lobot</sub></td>
<td align="center" width="140"><a href="logos/lovable"><img src="logos/lovable/mark-light.svg" width="48" height="48" alt="Lovable"></a><br><sub>Lovable</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/lovart"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/lovart/mark-dark.svg"><img src="logos/lovart/mark-light.svg" width="48" height="48" alt="Lovart"></picture></a><br><sub>Lovart</sub></td>
<td align="center" width="140"><a href="logos/luma"><img src="logos/luma/mark-light.svg" width="48" height="48" alt="Luma"></a><br><sub>Luma</sub></td>
<td align="center" width="140"><a href="logos/mastra"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/mastra/mark-dark.svg"><img src="logos/mastra/mark-light.svg" width="48" height="48" alt="Mastra"></picture></a><br><sub>Mastra</sub></td>
<td align="center" width="140"><a href="logos/mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/mcp/mark-dark.svg"><img src="logos/mcp/mark-light.svg" width="48" height="48" alt="MCP (Model Context Protocol)"></picture></a><br><sub>MCP</sub></td>
<td align="center" width="140"><a href="logos/mcpso"><img src="logos/mcpso/mark-light.svg" width="48" height="48" alt="MCP.so"></a><br><sub>MCP.so</sub></td>
<td align="center" width="140"><a href="logos/metaai"><img src="logos/metaai/mark-light.svg" width="48" height="48" alt="MetaAI"></a><br><sub>MetaAI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/metagpt"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/metagpt/mark-dark.svg"><img src="logos/metagpt/mark-light.svg" width="48" height="48" alt="MetaGPT"></picture></a><br><sub>MetaGPT</sub></td>
<td align="center" width="140"><a href="logos/midjourney"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/midjourney/mark-dark.svg"><img src="logos/midjourney/mark-light.svg" width="48" height="48" alt="Midjourney"></picture></a><br><sub>Midjourney</sub></td>
<td align="center" width="140"><a href="logos/monica"><img src="logos/monica/mark-light.svg" width="48" height="48" alt="Monica"></a><br><sub>Monica</sub></td>
<td align="center" width="140"><a href="logos/moxt"><img src="logos/moxt/mark-light.svg" width="48" height="48" alt="Moxt"></a><br><sub>Moxt</sub></td>
<td align="center" width="140"><a href="logos/myshell"><img src="logos/myshell/mark-light.svg" width="48" height="48" alt="MyShell"></a><br><sub>MyShell</sub></td>
<td align="center" width="140"><a href="logos/n8n"><img src="logos/n8n/mark-light.svg" width="48" height="48" alt="n8n"></a><br><sub>n8n</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/neuralwatt"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/neuralwatt/mark-dark.svg"><img src="logos/neuralwatt/mark-light.svg" width="48" height="48" alt="Neuralwatt"></picture></a><br><sub>Neuralwatt</sub></td>
<td align="center" width="140"><a href="logos/nokeep"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/nokeep/mark-dark.svg"><img src="logos/nokeep/mark-light.svg" width="48" height="48" alt="nokeep"></picture></a><br><sub>nokeep</sub></td>
<td align="center" width="140"><a href="logos/notebooklm"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/notebooklm/mark-dark.svg"><img src="logos/notebooklm/mark-light.svg" width="48" height="48" alt="NotebookLM"></picture></a><br><sub>NotebookLM</sub></td>
<td align="center" width="140"><a href="logos/novelai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/novelai/mark-dark.svg"><img src="logos/novelai/mark-light.svg" width="48" height="48" alt="NovelAI"></picture></a><br><sub>NovelAI</sub></td>
<td align="center" width="140"><a href="logos/openhuman"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/openhuman/mark-dark.svg"><img src="logos/openhuman/mark-light.svg" width="48" height="48" alt="OpenHuman"></picture></a><br><sub>OpenHuman</sub></td>
<td align="center" width="140"><a href="logos/openwebui"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/openwebui/mark-dark.svg"><img src="logos/openwebui/mark-light.svg" width="48" height="48" alt="OpenWebUI"></picture></a><br><sub>OpenWebUI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/phidata"><img src="logos/phidata/mark-light.svg" width="48" height="48" alt="Phidata"></a><br><sub>Phidata</sub></td>
<td align="center" width="140"><a href="logos/pika"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/pika/mark-dark.svg"><img src="logos/pika/mark-light.svg" width="48" height="48" alt="Pika"></picture></a><br><sub>Pika</sub></td>
<td align="center" width="140"><a href="logos/pixverse"><img src="logos/pixverse/mark-light.svg" width="48" height="48" alt="PixVerse"></a><br><sub>PixVerse</sub></td>
<td align="center" width="140"><a href="logos/player2"><img src="logos/player2/mark-light.svg" width="48" height="48" alt="Player2"></a><br><sub>Player2</sub></td>
<td align="center" width="140"><a href="logos/pollinations"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/pollinations/mark-dark.svg"><img src="logos/pollinations/mark-light.svg" width="48" height="48" alt="Pollinations"></picture></a><br><sub>Pollinations</sub></td>
<td align="center" width="140"><a href="logos/pydanticai"><img src="logos/pydanticai/mark-light.svg" width="48" height="48" alt="PydanticAI"></a><br><sub>PydanticAI</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/qingyan"><img src="logos/qingyan/mark-light.svg" width="48" height="48" alt="Qingyan (智谱清言)"></a><br><sub>Qingyan</sub></td>
<td align="center" width="140"><a href="logos/qvac"><img src="logos/qvac/mark-light.svg" width="48" height="48" alt="QVAC"></a><br><sub>QVAC</sub></td>
<td align="center" width="140"><a href="logos/recraft"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/recraft/mark-dark.svg"><img src="logos/recraft/mark-light.svg" width="48" height="48" alt="Recraft"></picture></a><br><sub>Recraft</sub></td>
<td align="center" width="140"><a href="logos/replit"><img src="logos/replit/mark-light.svg" width="48" height="48" alt="Replit"></a><br><sub>Replit</sub></td>
<td align="center" width="140"><a href="logos/runway"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/runway/mark-dark.svg"><img src="logos/runway/mark-light.svg" width="48" height="48" alt="Runway"></picture></a><br><sub>Runway</sub></td>
<td align="center" width="140"><a href="logos/sillytavern"><img src="logos/sillytavern/mark-light.svg" width="48" height="48" alt="SillyTavern"></a><br><sub>SillyTavern</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/slock"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/slock/mark-dark.svg"><img src="logos/slock/mark-light.svg" width="48" height="48" alt="Slock"></picture></a><br><sub>Slock</sub></td>
<td align="center" width="140"><a href="logos/smithery"><img src="logos/smithery/mark-light.svg" width="48" height="48" alt="Smithery"></a><br><sub>Smithery</sub></td>
<td align="center" width="140"><a href="logos/sourceful"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/sourceful/lockup-dark.svg"><img src="logos/sourceful/lockup-light.svg" width="48" height="48" alt="Sourceful"></picture></a><br><sub>Sourceful</sub></td>
<td align="center" width="140"><a href="logos/suno"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/suno/mark-dark.svg"><img src="logos/suno/mark-light.svg" width="48" height="48" alt="Suno"></picture></a><br><sub>Suno</sub></td>
<td align="center" width="140"><a href="logos/sync"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/sync/mark-dark.svg"><img src="logos/sync/mark-light.svg" width="48" height="48" alt="Sync"></picture></a><br><sub>Sync</sub></td>
<td align="center" width="140"><a href="logos/tabbit"><img src="logos/tabbit/mark-light.svg" width="48" height="48" alt="Tabbit"></a><br><sub>Tabbit</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/tavily"><img src="logos/tavily/mark-light.svg" width="48" height="48" alt="Tavily"></a><br><sub>Tavily</sub></td>
<td align="center" width="140"><a href="logos/tiangong"><img src="logos/tiangong/mark-light.svg" width="48" height="48" alt="Tiangong (天工)"></a><br><sub>Tiangong</sub></td>
<td align="center" width="140"><a href="logos/topazlabs"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/topazlabs/mark-dark.svg"><img src="logos/topazlabs/mark-light.svg" width="48" height="48" alt="TopazLabs"></picture></a><br><sub>TopazLabs</sub></td>
<td align="center" width="140"><a href="logos/tripo"><img src="logos/tripo/mark-light.svg" width="48" height="48" alt="Tripo"></a><br><sub>Tripo</sub></td>
<td align="center" width="140"><a href="logos/turix"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/turix/mark-dark.svg"><img src="logos/turix/mark-light.svg" width="48" height="48" alt="TuriX"></picture></a><br><sub>TuriX</sub></td>
<td align="center" width="140"><a href="logos/udio"><img src="logos/udio/mark-light.svg" width="48" height="48" alt="Udio"></a><br><sub>Udio</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/unstructured"><img src="logos/unstructured/mark-light.svg" width="48" height="48" alt="Unstructured"></a><br><sub>Unstructured</sub></td>
<td align="center" width="140"><a href="logos/v0"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/v0/mark-dark.svg"><img src="logos/v0/mark-light.svg" width="48" height="48" alt="V0 (Vercel)"></picture></a><br><sub>V0</sub></td>
<td align="center" width="140"><a href="logos/vectorizerai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/vectorizerai/mark-dark.svg"><img src="logos/vectorizerai/mark-light.svg" width="48" height="48" alt="Vectorizer.AI"></picture></a><br><sub>Vectorizer.AI</sub></td>
<td align="center" width="140"><a href="logos/venice"><img src="logos/venice/mark-light.svg" width="48" height="48" alt="Venice"></a><br><sub>Venice</sub></td>
<td align="center" width="140"><a href="logos/vidu"><img src="logos/vidu/mark-light.svg" width="48" height="48" alt="Vidu"></a><br><sub>Vidu</sub></td>
<td align="center" width="140"><a href="logos/viggle"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/viggle/mark-dark.svg"><img src="logos/viggle/mark-light.svg" width="48" height="48" alt="Viggle"></picture></a><br><sub>Viggle</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="logos/wandb"><img src="logos/wandb/mark-light.svg" width="48" height="48" alt="Weights & Biases"></a><br><sub>Weights & Biases</sub></td>
<td align="center" width="140"><a href="logos/workbuddy"><img src="logos/workbuddy/mark-light.svg" width="48" height="48" alt="WorkBuddy"></a><br><sub>WorkBuddy</sub></td>
<td align="center" width="140"><a href="logos/youmind"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/youmind/mark-dark.svg"><img src="logos/youmind/mark-light.svg" width="48" height="48" alt="YouMind"></picture></a><br><sub>YouMind</sub></td>
<td align="center" width="140"><a href="logos/yuanbao"><img src="logos/yuanbao/mark-light.svg" width="48" height="48" alt="Yuanbao (腾讯元宝)"></a><br><sub>Yuanbao</sub></td>
<td align="center" width="140"><a href="logos/zai"><picture><source media="(prefers-color-scheme: dark)" srcset="logos/zai/mark-dark.svg"><img src="logos/zai/mark-light.svg" width="48" height="48" alt="Z.ai"></picture></a><br><sub>Z.ai</sub></td>
</tr>
</table>
<!-- LOGOS:END -->

## Add or fix a logo

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The code is under the MIT License. Logos belong to their owners: see [NOTICE.md](NOTICE.md).
