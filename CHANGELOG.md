Changelog nginx with symfony >= 4.x

* v2.9 (2026-12-17)
	* update nginx to 1.31.11

* v2.8 (2026-11-19)
	* update nginx to 1.31.9

* v2.7 (2026-10-16)
	* update nginx to 1.31.7

* v2.6 (2026-06-29)
	* update nginx to 1.31

* v2.5 (2025-01-09)
	* update nginx to 1.27

* v2.4 (2024-01-23)
	* update nginx to 1.24

* v2.3 (2022-04-13)
	* Increase buffer to double to avoid errors with large headers

* v2.2 (2022-03-31)
	* Increase buffer to 16k to avoid issue when big headers

* v2.1 (2022-03-21)
	* Remove APP_ENV variable support
	* Change fastcgi_* parms to default values

* v2.0 (2022-02-14)
	* [FEATURE] Move to unix socket

* v1.4 (2021-10.13)
	* [FEATURE] Added Integration with Github Actions [#9](https://github.com/opositatest/nginx/pull/9)
	* Moved the directive "include" in to the custom setting to the end of file in nginx.conf to able overwrite any configure

* v1.3 (2021-09.17)
	* [FEATURE] Increase max file size to 30MB [#8](https://github.com/opositatest/nginx/pull/8)
	
* v1.2 (2021-05-31)
	* [FEATURE] Raise keepalive to 75s and set worker_process to auto[#7](https://github.com/opositatest/nginx/pull/7)
    
* v1.0
	* Remove https redirect