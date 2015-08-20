 /home/wei/.rvm/gems/ruby-2.2.2/gems/bundler-1.10.6/lib/bundler/cli/install.rb

[wei@localhost ntw]$ cat bin/bundle
#!/usr/bin/env ruby

# Exit cleanly from an early interrupt
Signal.trap("INT") { exit 1 }

current_path = File.expand_path('../', __FILE__)
bundler_path = File.expand_path('../vendor/bundle/ruby/2.2.0/gems/bundler-1.10.6/lib', current_path)
$LOAD_PATH.unshift bundler_path
require_relative '../vendor/bundle/ruby/2.2.0/gems/bundler-1.10.6/lib/bundler'
# Check if an older version of bundler is installed
p $LOAD_PATH
$LOAD_PATH.each do |path|
  if path =~ %r'/bundler-0\.(\d+)' && $1.to_i < 9
    err = "Looks like you have a version of bundler that's older than 0.9.\n"
    err << "Please remove your old versions.\n"
    err << "An easy way to do this is by running `gem cleanup bundler`."
    abort(err)
  end
end

require 'bundler/friendly_errors'
Bundler.with_friendly_errors do
  require 'bundler/cli'
  Bundler::CLI.start(ARGV, :debug => true)
end
[wei@localhost
試したところ、CRubyはWindows共有フォルダへアクセスできるが、JRubyはできないことが分かっていた。原因究明調査を行い、JRubyの固有問題と判明した。そこで、我々は、Javaのライブラリを利用することによりこの問題を解決することにした。

実際には、複合主キーの扱いの問題や特定のSQLを発行できない問題も発生した。
複合主キーの扱いの問題に対し、我々は、Railsバージョンに依存するライブラリ（Gem）を利用せずに、必要なリレーションメソッドを直接にモデルに定義することによりシンプルに解決することにした。
特定のSQLを発行できない問題に対し、我々は、Oracleデータベース接続用ライブラリ（Gem）を機能拡張することにより解決することにした。










Windowsサーバを利用し、業務アプリケーションを動かすことが多い。
Java製の業務アプリケーションが多い。
新しいアプリケーションを開発する時に、現行リソース（Windowsサーバ＋既存Javaライブラリ）を活用する上で、Rubyの恩恵を受けたいので、JRubyを採用し、新しい作業アプリケーションを開発する。

当社のWindowsサーバで動かす業務アプリケーション案件においても、JavaとJRubyそれそれの利点を比べた上で、JRubyを採用する事例が増えてきている。
しかし、不良なリリースや、JRuby固有の問題などに陥り、開発が予想外に苦労していた。
本発表では、JRubyでWindowsサーバで動かすRuby on Railsアプリケーションの開発で得たノウハウを紹介する。

・背景

当社では、昨年10月にある業務システムの再構築で、元もJavaで実装したアプリケーションをJRubyで新しいバージョンの開発を行いました。新しいアプリケーションのシステム要件として、以下の内容が含めている。
　既存のWindowsサーバをそのまま流用したく、Linuxサーバを使わない。アプリケーションサーバとデータベースサーバとファイルサーバがわかれていて、アプリケーションサーバとファイルサーバのやり取りはWindows共有フォルダを利用する。
　データベースは既存と同じくOracleDBを利用する。該当業務システムにいくつかアプリケーションが含まれ、再構築対象は一部アプリケーションのみなので、データベースの構造はできるだけ変更しない。
上記の要件以外に、開発費用を抑える上で、早期リリースを期待している。

JRuby、CRubyとJavaに対し、それぞれのメリット・デメリットを検討し、下記の理由でJRubyでRuby on Rails（以下Rails）でのアプリケーション開発を決定した。
　CRubyより、JRubyのほうはWindows上に動かす時の安定性が良いし、実行速度も高い、既存のJavaライブラリを流用でき、生産性も良い。
　Javaより、JRubyのほうは、プログラミングの時間短縮で、開発スピードを上げることができ、コストの削減と早期リリースを期待できる。


JRubyでRailsアプリケーションを開発する際に発生した問題点
JRuby上で。。。以下の問題が発生した。
　Windows共有フォルダへのアクセス問題
　Oracleデータベースへの接続問題
　セッション管理の問題
ここで上記のうち、Windows共有フォルダへのアクセス問題について挙げる。

Windows共有フォルダへのアクセス問題
　サブフォルダの作成ができない。
　－－－－－
原因と対策
　JRuby固有バグである。
　JavaのFileクラスを利用することで解決
　－－－
　－－－

　


http://www.limy.org/program/db/not_oracle.html
http://el.jibun.atmarkit.co.jp/rails/2011/04/crubyjruby-ac31.html
http://www.atmarkit.co.jp/ait/articles/0805/19/news116.html
http://builder.japan.zdnet.com/java/20385007/
http://el.jibun.atmarkit.co.jp/rails/2011/04/crubyjruby-ac31.html
http://www.mruby.jp/engineer_recruitment/fan_contents_08.php
http://www.engineyard.co.jp/blog/2012/rails-development-on-windows-seriously/
http://tsurugeek.hatenablog.jp/entry/20100419/1271680167
http://koiroha.blogspot.jp/2014/05/how-to-setup-jruby1.7-on-rails4-on-rubymine.html
http://www.tamoot.net/d/20111102.html
https://blogs.oracle.com/yosshi/entry/jruby_%E3%81%AE%E6%9C%80%E6%96%B0%E5%8B%95%E5%90%91%E3%81%A8_netbeans_glassfish_solaris
http://www.atmarkit.co.jp/ait/articles/0807/24/news140.html



Javaのライブラリを利用することや、Rubyのライブラリを拡張することで、上記の問題の一部を対応した。対応しにくい問題に対し、
実装上または運用上で回避するようにした。
本発表では、発生したこと問題と対策を詳しく説明する。

■JRuby適用時に良いと感じたこと
　コーディング負担の軽減
　Rubyでメタプログラミングを活用することで、Javaよりコードの量が大幅に減らせることができ、コーディングの負荷を軽減することが出来る。似たようなコードをあちこちに書かなくても簡単に実装可能なので、コードのメンテナンスがしやすくなる。
　Javaライブラリとの親和性
　既存のJavaライブラリをそのまま流用できるので、開発コストを抑えられる。Javaに慣れた開発者であっても、Javaライブラリのノウハウが活用できるので、JRubyに対する抵抗感が少ない。
　RubyライブラリとJavaライブラリ両方利用でき、必要に応じて自由に選択できるので、プロジェクト計画の段階でJRubyの適用は納得させやすい。
　JVMやJavaのアプリケーションサーバに対するノウハウを使い回せる
　Java製の既存システムを再構築する時に、JRuby適用のために、新しいサーバを増やす必要がないし、運用方法も変わらなくても済ませるので、JRuby適用のコストがかなり少ない。
　本発表では、開発事例をもとにJRuby適用時に良かったことを説明する。

■まとめ
　今回の開発で、いくつか問題が起こったが、既存のリソースを活用しつつ、JRubyのメリットを享受でき、コストが予算内で収めて計画通りにリリースできた。Java製のWebアプリケーションを再構築する時に、JRubyを適用すれば、既存リソースを活用できるし、生産性の向上も期待できる。本発表では、WindowsでJRubyを用いた業務アプリケーションの開発で得たノウハウと実感したJRubyの実力を詳しく説明する。


