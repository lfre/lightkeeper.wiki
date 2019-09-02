This document describes all the configuration options you may configure in a Lightkeeper configuration file. Any config you define applies to the whole repository (e.g. if you have a monorepo).

## Routes

An array of one or more URL routes.

Routes can be either a `string`, or an `object`. It can extend the `baseURL`, or use a separate domain if it begins with an http(s) scheme. Macros available:

<details>
<summary>
	URL Macros
</summary>

| Macro | Details |
| ----  | ------  |
| `{pr_number}` | The Pull Request Number. |
| `{repo}` | A _slugified_ repo name. |
| `{branch}` | A _slugified_ branch name. |
| `{commit_hash}` | The full commit SHA. |
| `{commit_hash:n}` | A trimmed SHA, where `n` is a digit. |
| *`{target_url}` | The target url from the Github Response. |
| **`{environment_url}` | The url from the Deployment status. |

\* Available for statuses and deployments.

\** Available for deployments only.

</details>

Configuration object for routes:

| Name | Type(s) | Description | Required | Default |
| ---  | ------- | ----------- | -------- | ------- |
| url | _String_ | The URL route | ✅ | — |
| settings | _String_ / _Object_ | The shared settings name, or object | — | Global settings |

If `settings` is an object, it can extend a global or shared setting, and override properties on top.

| Name | Type(s) | Description | Default |
| --- | --- | --- | --- |
| extends | _Boolean_ / _String_ | The shared setting name, or `true` for global | N/A |

## Settings

There are 4 available options:

- **categories** Lighthouse Scores

	| Name | Type(s) | Description |
	| --- | ---- | ----- |
	| performance | _Number_ / _Object_ | The Performance Score |
	| accessibility | _Number_ / _Object_ | The Accessibility Score |
	| best-practices | _Number_ / _Object_ | The Best Practices Score |
	| pwa | _Number_ / _Object_ | The Progressive Web App Score |

	If the value is an object, it can have up to 3 options:

	| Name | Type | Description | Default |
	| --- | ---- | ---- | ---- |
	| target | _Number_ | The score's target | — |
	| threshold | _Number_ | A number that will subtracted from target | — |
	| warning | _Number_ | A number added to threshold | 25% of threshold |

- **budgets** - An array of [LightWallet budgets](https://developers.google.com/web/tools/lighthouse/audits/budgets) (Resource Sizes, Resource Counts)

	Lightkeeper additions: `threshold`, `warning` for each budget. E.g:

	```json
	"resourceSizes": [
          {
            "resourceType": "script",
            "budget": 300,
            "threshold" : 100,
            "warning" : 20
          }
	]
	```
	For the above scenario, 400kb will pass and anything above 380kb will log a warning.

	> For LightWallet budgets, `threshold` is added on top of budget since lower is better.

- **lighthouse**
	The Lighthouse URL and options.

	| Name | Type | Description | Default | Reserved |
	| --- | --- | --- | --- | --- |
	| url  | _String_ | The Lighthouse endpoint | Lightkeeper | — |
	| options | _Object_ | Lighthouse CLI [options](https://github.com/GoogleChrome/lighthouse/blob/master/types/externs.d.ts#L85) | [Lighthouse Defaults](https://github.com/GoogleChrome/lighthouse/blob/master/lighthouse-core/config/constants.js#L44,L54) | port, output, logLevel |
    | config | _Object_ | Lighthouse [configuration](https://github.com/GoogleChrome/lighthouse/blob/master/docs/configuration.md#properties) | [Lighthouse Full](https://github.com/GoogleChrome/lighthouse/blob/master/lighthouse-core/config/full-config.js) | —
	| headers | _Object_ | Optional headers for external Lighthouse endpoints | — | —
	| puppeteerConfig | _Object_ | The puppeteer [configuration](https://github.com/GoogleChrome/puppeteer/blob/master/docs/api.md#puppeteerlaunchoptions) | — | args, executablePath |

> 
- If the Lighthouse endpoint is external:
	- The Github installation node is sent as an `Authentication` header by default
	- Optional headers are sent
	- All other properties outside of the reserved above are sent as a POST body.

- **reportOnly**

	| Type | Description | Default |
	| ---  | ----------- | ------- |
	| _Boolean_ | Controls if failures from this URL should fail the overall build | `false` |

## Shared Settings

Key/value pairs of setting objects. `sharedSettings` is a single top-level property. `extends` can only be `true` to prevent recursion.

```json
"sharedSettings" : {
    "my-custom-setting" : {
       "extends": true,
       "categories: {...}
    }
}
```