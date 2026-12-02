macos_deployment_target = '13.0'
platform :osx, macos_deployment_target

target 'I18nChecker' do
  # Comment the next line if you don't want to use dynamic frameworks
  #  use_frameworks!

  pod 'RegexKitLite', :git => 'https://github.com/dadadong/RegexKitLite.git', :branch => 'main'

  # xlsx 解析
  pod 'CoreXLSX'
  
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = macos_deployment_target
    end
  end
end
