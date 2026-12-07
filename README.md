# Kenxgzhr5

https://raw.githubusercontent.com/Kenxgzhr5/Cinecalidadd3835ds/main/manifest.json
{
  "name": "CineCalidad Latino",
  "version": "1.0.1",
  "description": "Películas, series, animes y novelas en español latino desde CineCalidad (cinecalidad.org).",
  "author": "Kenxgzhr5",
  "scrapers": [
    {
      "id": "cinecalidad-latino",
      "name": "CineCalidad",
      "description": "Latino desde cinecalidad.org: películas, series, animes y novelas.",
      "version": "1.0.1",
      "author": "Kenxgzhr5",
      "supportedTypes": ["movie", "tv"],
      "filename": "providers/cinecalidad.js",
      "enabled": true,
      "contentLanguage": ["es"],
      "formats": ["m3u8", "mp4"],
      "logo": "https://www.google.com/s2/favicons?domain=cinecalidad.org&sz=128",
      "limited": false,
      "disabledPlatforms": [],
      "hasSettings": false,
      "supportsExternalPlayer": true
    }
  ]
}

'use strict';
/*
 * CineCalidad (cinecalidad.org) para Nuvio.
 * API JSON del sitio (/wp-api/v1): búsqueda, ficha, episodios y servidores.
 * Resuelve los embeds a HLS/MP4 directo. Sin dependencias.
 */

var UA = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36';
var SITE = 'https://cinecalidad.org';
var API = SITE + '/wp-api/v1';
var FALLBACK_KEY = '439c478a771f35c05022f9feabcca01c';
var TYPES = { movie: ['movies'], tv: ['tvshows', 'animes', 'novels'] };
var MIRRORS = { 'hglink.to': 'vibuxer.com' };
var SERVERS = [
  ['vimeos', 'Vimeos'], ['goodstream', 'GoodStream'], ['hlswish', 'StreamWish'],
  ['streamwish', 'StreamWish'], ['strwish', 'StreamWish'], ['vibuxer', 'StreamWish'],
  ['vidhide', 'VidHide'], ['dintezuvio', 'VidHide'], ['voe', 'VOE'],
  ['filemoon', 'Filemoon'], ['streamhide', 'StreamHide'], ['ahvsh', 'StreamHide'],
  ['lulustream', 'LuluStream'], ['vudeo', 'Vudeo'], ['uqload', 'Uqload'], ['ok.ru', 'OK.RU']
];
var AD_MARKERS = ['google-analytics', 'googletagmanager', 'big_buck_bunny', 'test-videos.co.uk'];

/* ---------- utilidades ---------- */

function uniq(arr) {
  var seen = {}, out = [];
  arr.forEach(function (v) { if (v && !seen[v]) { seen[v] = 1; out.push(v); } });
  return out;
}

var B64 = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/';

function b64decode(input) {
  if (typeof atob === 'function') { try { return atob(input); } catch (e) {} }
  var str = String(input || '').replace(/[^A-Za-z0-9+/=]/g, '');
  var out = '', i = 0;
  while (i < str.length) {
    var c1 = B64.indexOf(str.charAt(i++));
    var c2 = B64.indexOf(str.charAt(i++));
    var c3 = B64.indexOf(str.charAt(i++));
    var c4 = B64.indexOf(str.charAt(i++));
    out += String.fromCharCode((c1 << 2) | (c2 >> 4));
    if (c3 > -1) out += String.fromCharCode(((c2 & 15) << 4) | (c3 >> 2));
    if (c4 > -1) out += String.fromCharCode(((c3 & 3) << 6) | c4);
  }
  return out;
}

function rot13(s) {
  return String(s || '').replace(/[a-zA-Z]/g, function (ch) {
    var base = ch <= 'Z' ? 65 : 97;
    return String.fromCharCode((ch.charCodeAt(0) - base + 13) % 26 + base);
  });
}

function slugOf(s) {
  var v = String(s || '');
  if (v.normalize) v = v.normalize('NFD').replace(/[\u0300-\u036f]/g, '');
  return v.toLowerCase().replace(/[^a-z0-9\s-]/g, '').replace(/\s+/g, '-').replace(/-+/g, '-').replace(/^-|-$/g, '');
}

function hostOf(url) {
  var m = /^https?:\/\/([^/?#]+)/i.exec(String(url || ''));
  return m ? m[1].toLowerCase().replace(/^www\./, '') : '';
}

function serverName(url) {
  var h = hostOf(url);
  for (var i = 0; i < SERVERS.length; i++) if (h.indexOf(SERVERS[i][0]) > -1) return SERVERS[i][1];
  return h || 'Servidor';
}

function abs(u, base) {
  if (!u) return null;
  if (/^https?:\/\//i.test(u)) return u;
  if (u.indexOf('//') === 0) return 'https:' + u;
  var root = /^(https?:\/\/[^/]+)/i.exec(base || SITE);
  if (!root) return null;
  return u.charAt(0) === '/' ? root[1] + u : root[1] + '/' + u;
}

function get(url, extra) {
  var headers = {
    'User-Agent': UA,
    'Accept': 'text/html,application/xhtml+xml,application/json;q=0.9,*/*;q=0.8',
    'Accept-Language': 'es-MX,es;q=0.9,en;q=0.8'
  };
  if (extra) for (var k in extra) headers[k] = extra[k];
  return fetch(url, { headers: headers, redirect: 'follow' });
}

/* ---------- API del sitio ---------- */

function api(path, params) {
  var qs = Object.keys(params || {}).filter(function (k) {
    return params[k] !== undefined && params[k] !== null && params[k] !== '';
  }).map(function (k) {
    return encodeURIComponent(k) + '=' + encodeURIComponent(params[k]);
  }).join('&');
  return get(API + path + (qs ? '?' + qs : ''), { 'Accept': 'application/json', 'Referer': SITE + '/' })
    .then(function (res) { return res.ok ? res.text() : null; })
    .then(function (txt) {
      if (!txt) return null;
      var body;
      try { body = JSON.parse(txt); } catch (e) { return null; }
      return body && !body.error ? body.data : null;
    })
    .catch(function () { return null; });
}

/* ---------- TMDB ---------- */

function tmdbKey() {
  try { if (typeof TMDB_API_KEY === 'string' && TMDB_API_KEY) return TMDB_API_KEY; } catch (e) {}
  try { if (typeof globalThis !== 'undefined' && globalThis.TMDB_API_KEY) return globalThis.TMDB_API_KEY; } catch (e) {}
  return FALLBACK_KEY;
}

function tmdbInfo(id, type) {
  var tmdbType = type === 'tv' ? 'tv' : 'movie';
  var langs = ['es-MX', 'es-ES', 'en-US'];
  return Promise.all(langs.map(function (lang) {
    return get('https://api.themoviedb.org/3/' + tmdbType + '/' + id + '?api_key=' + tmdbKey() + '&language=' + lang)
      .then(function (r) { return r.ok ? r.json() : null; })
      .catch(function () { return null; });
  })).then(function (all) {
    var base = all[0] || all[1] || all[2];
    if (!base) return null;
    var pick = function (d) { return d ? (tmdbType === 'movie' ? d.title : d.name) : null; };
    var year = String(base.release_date || base.first_air_date || '').slice(0, 4);
    return {
      titles: [pick(all[0]), pick(all[1]), pick(all[2]), base.original_title || base.original_name],
      year: /^\d{4}$/.test(year) ? year : ''
    };
  }).catch(function () { return null; });
}

/* ---------- localizar el título ---------- */

function single(type, slug) {
  return api('/single/' + type, { slug: slug, postType: type }).then(function (p) {
    return p && p._id ? p : null;
  });
}

function searchPost(type, slug, year) {
  var words = slug.split('-').filter(Boolean);
  var queries = [];
  if (words.length) queries.push(words.join(' '));
  var longest = words.slice().sort(function (a, b) { return b.length - a.length; })[0];
  if (longest && longest.length >= 3) queries.push(longest);
  var base = slug.replace(/-\d{1,2}$/, '');
  var i = 0;
  function next() {
    if (i >= queries.length) return Promise.resolve(null);
    return api('/search', { postType: type, q: queries[i++], postsPerPage: 30 }).then(function (data) {
      var posts = (data && data.posts) || [];
      var hit = null;
      for (var j = 0; j < posts.length && !hit; j++) {
        var p = posts[j];
        if (!p || !p._id || !p.slug) continue;
        var m = /^(.*?)-((?:19|20)\d{2})(?:-\d{1,2})?$/.exec(p.slug);
        var pSlug = m ? m[1] : p.slug;
        var pYear = m ? m[2] : '';
        if (pSlug !== slug && pSlug !== base) continue;
        if (year && pYear && pYear !== year) continue;
        hit = p;
      }
      return hit || next();
    });
  }
  return next();
}

function findPost(type, slug, year) {
  var candidates = year ? [slug + '-' + year, slug] : [slug];
  var i = 0;
  function next() {
    if (i >= candidates.length) return searchPost(type, slug, year);
    return single(type, candidates[i++]).then(function (p) { return p || next(); });
  }
  return next();
}

function findAny(types, slug, year) {
  var i = 0;
  function next() {
    if (i >= types.length) return Promise.resolve(null);
    return findPost(types[i++], slug, year).then(function (p) { return p || next(); });
  }
  return next();
}

function locate(type, info) {
  var types = TYPES[type];
  var slugs = uniq(info.titles.map(slugOf).filter(function (s) { return s && s.length > 1; }));
  var i = 0;
  function next() {
    if (i >= slugs.length) return Promise.resolve(null);
    return findAny(types, slugs[i++], info.year).then(function (p) { return p || next(); });
  }
  return next();
}

/* ---------- servidores ---------- */

function player(postId, parentType) {
  var params = { postId: postId, demo: 0 };
  if (parentType) params.parentType = parentType;
  return api('/player', params).then(function (data) {
    return ((data && data.embeds) || []).filter(function (e) {
      return e && e.url && /^https?:\/\//i.test(e.url) && !/youtube\.com|youtu\.be/i.test(e.url);
    });
  });
}

function embedQuality(embed) {
  var text = String((embed && embed.quality) || '') + ' ' + String((embed && embed.url) || '');
  var m = /(\d{3,4})\s*p/i.exec(text);
  if (m) return m[1] + 'p';
  if (/4k|uhd/i.test(text)) return '2160p';
  if (/full\s*hd/i.test(text)) return '1080p';
  if (/\bhd\b/i.test(text)) return '720p';
  return 'HD';
}

function embedLabel(embed) {
  var server = String((embed && embed.server) || '');
  if (!server || /^online$/i.test(server)) server = serverName(embed && embed.url);
  return server + (embed && embed.lang ? ' · ' + embed.lang : '');
}

function episodeEmbeds(show, season, episode) {
  return api('/single/episodes/list', { _id: show._id, season: season, page: 1, postsPerPage: 100 })
    .then(function (data) {
      var list = (data && data.posts) || [];
      var found = null;
      for (var i = 0; i < list.length && !found; i++) {
        var e = list[i] && list[i].episode ? list[i].episode : list[i];
        if (e && e._id && Number(e.episode_number) === Number(episode)) found = e;
      }
      if (!found) return [];
      return player(found._id, show.type || 'tvshows');
    });
}

/* ---------- resolver embeds ---------- */

function unpack(p, a, c, k) {
  function sym(m) {
    return (m < a ? '' : sym(Math.floor(m / a))) + ((m = m % a) > 35 ? String.fromCharCode(m + 29) : m.toString(36));
  }
  while (c--) if (k[c]) p = p.replace(new RegExp('\\b' + sym(c) + '\\b', 'g'), k[c]);
  return p;
}

function unpackAll(html) {
  var out = [];
  var re = /eval\s*\(\s*function\s*\(\s*p\s*,\s*a\s*,\s*c\s*,\s*k\s*,\s*e\s*,\s*[dr]\s*\)[\s\S]*?\}\s*\(\s*(['"])([\s\S]*?)\1\s*,\s*(\d+)\s*,\s*(\d+)\s*,\s*(['"])([\s\S]*?)\5\.split\(['"]\|['"]\)/gi;
  var m;
  while ((m = re.exec(html)) !== null) {
    try { out.push(unpack(m[2], parseInt(m[3], 10), parseInt(m[4], 10), m[6].split('|'))); } catch (e) {}
  }
  return out;
}

function voeDecode(encoded) {
  try {
    var v = rot13(encoded);
    ['@$', '^^', '~@', '%?', '*~', '!!', '#&'].forEach(function (mark) { v = v.split(mark).join('_'); });
    v = v.split('_').join('');
    var first = b64decode(v);
    var shifted = '';
    for (var i = 0; i < first.length; i++) shifted += String.fromCharCode(first.charCodeAt(i) - 3);
    return JSON.parse(b64decode(shifted.split('').reverse().join('')));
  } catch (e) { return null; }
}

function collectVoe(html) {
  var out = [], m;
  var jsonRe = /<script[^>]+type=["']application\/json["'][^>]*>([\s\S]*?)<\/script>/gi;
  while ((m = jsonRe.exec(html)) !== null) {
    try {
      var parsed = JSON.parse(m[1].trim());
      if (Array.isArray(parsed)) parsed.forEach(function (x) { if (typeof x === 'string' && x.length > 40) out.push(x); });
    } catch (e) {}
  }
  return out;
}

function extractUrl(text) {
  var clean = String(text || '').replace(/\\\//g, '/');
  var patterns = [
    /["']hls4["']\s*:\s*["']([^"']+\.m3u8[^"']*)["']/i,
    /["'](?:hls2|hls3|hls|file|source)["']\s*:\s*["']([^"']+\.(?:m3u8|mp4)[^"']*)["']/i,
    /(?:file|source|src|url)\s*[:=]\s*["']([^"']+\.(?:m3u8|mp4)[^"']*)["']/i,
    /(https?:\/\/[^\s"'<>\\]+\.m3u8[^\s"'<>\\]*)/i,
    /(https?:\/\/[^\s"'<>\\]+\.mp4[^\s"'<>\\]*)/i
  ];
  for (var i = 0; i < patterns.length; i++) {
    var m = patterns[i].exec(clean);
    if (!m) continue;
    var u = m[1];
    if (u.indexOf('aHR0') === 0) { try { u = b64decode(u); } catch (e) {} }
    if (!/^https?:\/\//i.test(u)) continue;
    var lower = u.toLowerCase();
    if (AD_MARKERS.some(function (a) { return lower.indexOf(a) > -1; })) continue;
    return u;
  }
  return null;
}

function streamOf(url, referer) {
  var headers = { 'User-Agent': UA, 'Referer': referer || SITE + '/', 'Origin': 'https://' + (hostOf(referer) || 'cinecalidad.org') };
  return { url: url, headers: headers };
}

function resolveEmbed(url, referer, depth) {
  if (!url || depth > 2) return Promise.resolve(null);
  var host = hostOf(url);
  var target = MIRRORS[host] ? url.replace(host, MIRRORS[host]) : url;
  return get(target, { Referer: referer || SITE + '/', Origin: 'https://' + hostOf(target) })
    .then(function (res) { return res.ok ? res.text() : null; })
    .then(function (html) {
      if (!html) return null;
      if (/voe|cloudwindow/i.test(target)) {
        var payloads = collectVoe(html);
        for (var i = 0; i < payloads.length; i++) {
          var data = voeDecode(payloads[i]);
          var cand = data && (data.source || data.file || data.hls || data.direct_access_url);
          if (cand && /^https?:\/\//i.test(cand)) return streamOf(cand, target);
        }
      }
      var unpacked = unpackAll(html);
      for (var j = 0; j < unpacked.length; j++) {
        var hit = extractUrl(unpacked[j]);
        if (hit) return streamOf(hit, target);
      }
      var direct = extractUrl(html);
      if (direct) return streamOf(direct, target);
      var iframe = /<iframe[^>]+src=["']([^"']+)["']/i.exec(html);
      if (iframe) {
        var next = abs(iframe[1], target);
        if (next && next !== target) return resolveEmbed(next, target, depth + 1);
      }
      var redirect = /(?:window|self)\.location(?:\.href)?\s*=\s*["']([^"']+)["']/i.exec(html);
      if (redirect) {
        var to = abs(redirect[1], target);
        if (to && to !== target) return resolveEmbed(to, target, depth + 1);
      }
      return null;
    })
    .catch(function () { return null; });
}

/* ---------- entrada ---------- */

function getStreams(rawId, mediaType, season, episode) {
  var type = mediaType === 'tv' || mediaType === 'series' ? 'tv' : 'movie';
  var m = String(rawId || '').match(/(\d+)/);
  if (!m) return Promise.resolve([]);
  var id = m[1];
  if (type === 'tv' && (!season || !episode)) return Promise.resolve([]);

  return tmdbInfo(id, type).then(function (info) {
    if (!info) return [];
    return locate(type, info).then(function (post) {
      if (!post) {
        console.log('[CineCalidad] sin coincidencia para ' + info.titles.join(' / ') + ' (' + info.year + ')');
        return [];
      }
      console.log('[CineCalidad] ' + post.type + ' ' + post.slug);
      if (type === 'movie') return player(post._id);
      return episodeEmbeds(post, season, episode);
    });
  }).then(function (embeds) {
    var seen = {};
    var list = (embeds || []).filter(function (e) {
      if (!e || !e.url || seen[e.url]) return false;
      seen[e.url] = 1;
      return true;
    }).slice(0, 8);
    if (!list.length) return [];
    return Promise.all(list.map(function (embed) {
      var name = embedLabel(embed);
      return resolveEmbed(embed.url, SITE + '/', 0).then(function (stream) {
        if (!stream) return null;
        var quality = embedQuality(embed);
        return {
          name: 'CineCalidad · ' + name,
          title: name + ' · ' + quality,
          url: stream.url,
          quality: quality,
          headers: stream.headers,
          behaviorHints: { notWebReady: true, proxyHeaders: { request: stream.headers } }
        };
      });
    })).then(function (all) {
      var out = all.filter(Boolean);
      console.log('[CineCalidad] ' + out.length + '/' + list.length + ' servidores resueltos');
      return out;
    });
  }).catch(function (e) {
    console.log('[CineCalidad] error: ' + (e && e.message));
    return [];
  });
}

module.exports = { getStreams: getStreams };
# CineCalidad para Nuvio

Scraper no oficial de CineCalidad (cinecalidad.org) para Nuvio: películas, series, animes y novelas en latino.

## Instalar

1. El repo debe ser público y estos archivos estar en la rama `main`, con `providers/cinecalidad.js` en su carpeta.
2. Comprueba que abre el manifiesto:
   https://raw.githubusercontent.com/Kenxgzhr5/Cinecalidadd3835ds/main/manifest.json
3. En Nuvio: Perfil → Content & Discovery → Plugins → pega esa URL → **Install Plugins repository** → activa **CineCalidad**.
   En TV: Ajustes → Plugins → Agregar, misma URL.

El scraper no trae carátulas: Nuvio lo usa como fuente de servidores para el título que abres, así que necesitas además un catálogo o add-on para navegar.

## Cómo funciona

Pide el título a TMDB (es-MX, es-ES, en-US), arma los slugs y busca la ficha en `/single/movies` o en `tvshows`/`animes`/`novels`; en series localiza el episodio con `/single/episodes/list` y obtiene los embeds de `/player`, que resuelve a HLS/MP4 (desempaqueta `eval`, decodifica VOE, sigue iframes y redirecciones) y devuelve con sus cabeceras.

Depende de que el sitio mantenga su API y de que los hosts se dejen resolver; los embeds de Videoapp y los que piden captcha suelen fallar y se descartan sin cortar el resto.
