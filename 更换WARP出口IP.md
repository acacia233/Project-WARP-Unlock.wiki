由于Netflix会持续性的封锁大流量的IP，所以可能需要更换出口IP达到不间断解锁的目的

更换脚本的原理完全copy自lmc999的[流媒体检测脚本](https://github.com/lmc999/RegionRestrictionCheck)，在此先表示谢意

使用方法：
下载脚本后，需要编辑前面的变量部分
- Interface：若使用本项目的一键脚本，则网卡名即为wg。使用其他项目/一键脚本的请自行修改为网卡名
- Region：需要Netflix的解锁区域。区域采用两小写字母（如需要香港地区，则填入hk），美国地区直接保持空即可
- Telegram_Token：脚本自带的简易Bot推送消息功能，此处为bot的Token（不填写不影响使用）
- Telegram_ChatID：脚本自带的简易bot推送消息功能，此处为bot推送的消息ID（不填写不影响使用）

Crontab自动执行个人建议根据难易程度进行调整，如果是使用的本项目的脚本，切换一次IP大概需要5~8s，建议调整10min检测一次

```
SHELL=/bin/bash
*/10 * * * * bash /path/to/scirpt/switch.sh
```