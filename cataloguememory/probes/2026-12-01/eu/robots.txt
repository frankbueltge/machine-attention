#
# robots.txt
#
# This file is to prevent the crawling and indexing of certain parts
# of your site by web crawlers and spiders run by sites like Yahoo!
# and Google. By telling these "robots" where not to go on your site,
# you save bandwidth and server resources.
#
# This file will be ignored unless it is at the root of your host:
# Used:    http://example.com/robots.txt
# Ignored: http://example.com/site/robots.txt
#
# For more information about the robots.txt standard, see:
# http://www.robotstxt.org/robotstxt.html

User-agent: *
# CSS, JS, Images
Allow: /core/*.css$
Allow: /core/*.css?
Allow: /core/*.js$
Allow: /core/*.js?
Allow: /core/*.gif
Allow: /core/*.jpg
Allow: /core/*.jpeg
Allow: /core/*.png
Allow: /core/*.svg
Allow: /profiles/*.css$
Allow: /profiles/*.css?
Allow: /profiles/*.js$
Allow: /profiles/*.js?
Allow: /profiles/*.gif
Allow: /profiles/*.jpg
Allow: /profiles/*.jpeg
Allow: /profiles/*.png
Allow: /profiles/*.svg
# Directories
Disallow: /core/
Disallow: /profiles/
# Files
Disallow: /README.txt
Disallow: /web.config
# Paths (clean URLs)
Disallow: /admin/
Disallow: /comment/reply/
Disallow: /filter/tips
Disallow: /node/add/
Disallow: /search/
Disallow: /user/register
Disallow: /user/password
Disallow: /user/login
Disallow: /user/logout
# Paths (no clean URLs)
Disallow: /index.php/admin/
Disallow: /index.php/comment/reply/
Disallow: /index.php/filter/tips
Disallow: /index.php/node/add/
Disallow: /index.php/search/
Disallow: /index.php/user/password
Disallow: /index.php/user/register
Disallow: /index.php/user/login
Disallow: /index.php/user/logout

Disallow: /*&sort=*
Disallow: /*&bounds=*
Disallow: /*feedback/form?type=*
Disallow: /*search?*
Disallow: /*?query=*
Disallow: /*?keywords=*
Disallow: /*?type=highlights
Disallow: /*?title=*
Disallow: /api/hub/repo/datasets/*.jsonld?
Disallow: /api/hub/repo/datasets/*.rdf?
Disallow: /api/hub/search/*
Disallow: /api/hub/repo/*
Disallow: /api/mqa/cache/*
Disallow: /api/mqa/shacl/*
Disallow: /sparql* 
Disallow: /en/export-use-case/*

Sitemap: https://data.europa.eu/sitemap.xml
Sitemap: https://data.europa.eu/en/sitemap.xml

Sitemap: https://data.europa.eu/dashboard/sitemap.xml
Sitemap: https://data.europa.eu/dashboard/en/sitemap.xml

User-agent: Googlebot
Disallow: /data/datasets/*/embed
Disallow: /*useNormalizedId=true
Disallow: /api/hub/search//feeds/datasets/.rss
Disallow: /api/hub/repo/datasets/*.jsonld?
Disallow: /api/hub/repo/datasets/*.rdf?
Disallow: /api/hub/search/*
Disallow: /api/hub/repo/*
Disallow: /api/mqa/cache/*
Disallow: /api/mqa/shacl/*
Disallow: /sparql* 
Disallow: /en/export-use-case/*

User-agent: Bingbot
Disallow: /data/datasets/*/embed
Disallow: /*useNormalizedId=true
Disallow: /api/hub/search//feeds/datasets/.rss
Disallow: /api/hub/repo/datasets/*.jsonld?
Disallow: /api/hub/repo/datasets/*.rdf?
Disallow: /api/hub/search/*
Disallow: /api/hub/repo/*
Disallow: /api/mqa/cache/*
Disallow: /api/mqa/shacl/*
Disallow: /sparql* 
Disallow: /en/export-use-case/*
