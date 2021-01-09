Let's Encrypt Add-on 자동화

`- alias: "System - Let's Encrypt Renewal"`
  `trigger:`
    `platform: time`
    `at: '01:25:00'`
  `action:`
    `- service: hassio.addon_restart`
      `data:`
        `addon: core_letsencrypt`

https://community.home-assistant.io/t/lets-encrypt-add-on-how-to-get-automatic-renewal/171236/3
https://github.com/Twanislas/home-assistant/blob/7266ab830a6895a939e593dca1181489c75e91cc/automation/system.yaml#L1