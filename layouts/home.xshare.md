{{- $share := (os.Getenv "HUGO_X_SHARE" | default "{}") | transform.Unmarshal -}}
{{- $links := slice -}}
{{- range where site.RegularPages "Section" "in" (slice "posts" "snacks") -}}
  {{- if in $share.paths (printf "content/%s" .File.Path) -}}
    {{- $text := .Params.tweet | default "" | strings.TrimSpace -}}
    {{- $html := .OutputFormats.Get "html" -}}
    {{- if and $text $html -}}
      {{- $query := querify "text" $text "url" $html.Permalink -}}
      {{- $links = $links | append (printf "- [Post on X](<https://x.com/intent/tweet/?%s>) — <%s>" $query $html.Permalink) -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
{{- with $links -}}
## Post on X

{{ delimit . "\n" }}
{{ end -}}
