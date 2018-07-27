= Rewrite URI and QS to lowercase

RewriteMap  lc int:tolower
RewriteCond %{REQUEST_URI} /SEARCH
RewriteRule ^ ${lc:%{REQUEST_URI}}?${lc:%{QUERY_STRING}} [L,R=301]
