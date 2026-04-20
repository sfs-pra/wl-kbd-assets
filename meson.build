project('wl-kbd-assets', version: '0.2.0')

install_subdir(
  'data/flags',
  install_dir: join_paths(get_option('datadir'), 'wl-kbd-assets')
)

install_subdir(
  'data/xkeyboardconfig',
  install_dir: join_paths(get_option('datadir'), 'wl-kbd-assets')
)

flag_icon_codes = [
  'ar', 'br', 'ch', 'cn', 'cz', 'de', 'et', 'fi', 'fr', 'gb', 'gr',
  'id', 'in', 'it', 'jp', 'nl', 'pl', 'ru', 'se', 'tr', 'ua', 'us',
]

foreach code : flag_icon_codes
  foreach prefix : ['wl-kbd-layout-', 'labwc-kbd-layout-']
    configure_file(
      input: 'data/flags/' + code + '.svg',
      output: prefix + code + '.svg',
      copy: true,
      install: true,
      install_dir: join_paths(get_option('datadir'), 'icons', 'hicolor', 'scalable', 'status')
    )
  endforeach
endforeach
