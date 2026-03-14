pipeline {
    // 指定在Windows节点执行（需确保Jenkins节点配置了Windows代理）
    agent any
    // 构建环境配置
    environment {
        // 自定义Python路径（你的Python安装地址）
        PYTHON_PATH = 'E:\\python39\\python.exe'
        // GitHub仓库地址
        GIT_REPO = 'https://github.com/wangxing4969/My-demo'
        // 分支名称
        GIT_BRANCH = 'master'
        // 代码拉取后的本地工作目录（可自定义）
        WORK_DIR = "${WORKSPACE}\\my-demo-code"
    }
    // 构建阶段
    stages {
        // 1. 拉取GitHub代码
        stage('拉取代码') {
            steps {
                echo '开始从GitHub拉取代码...'
                // 删除旧代码目录（避免缓存）
                bat "if exist ${WORK_DIR} rmdir /s /q ${WORK_DIR}"
                // 克隆指定分支代码
                git url: "${GIT_REPO}",
                    branch: "${GIT_BRANCH}",
                    destination: "${WORK_DIR}",
                    credentialsId: '' // 如果是私有仓库，需配置Jenkins凭证ID并填写此处
                echo '代码拉取完成！'
            }
        }

        // 2. 安装依赖（如果有requirements.txt）
        stage('安装依赖') {
            steps {
                echo '开始安装Python依赖...'
                // 进入代码目录
                dir("${WORK_DIR}") {
                    // 检查是否有requirements.txt，有则安装依赖
                    bat """
                        if exist requirements.txt (
                            ${PYTHON_PATH} -m pip install --upgrade pip
                            ${PYTHON_PATH} -m pip install -r requirements.txt
                        ) else (
                            echo 未找到requirements.txt，跳过依赖安装
                        )
                    """
                }
                echo '依赖安装完成！'
            }
        }

        // 3. 执行自动化测试
        stage('执行自动化测试') {
            steps {
                echo '开始执行自动化测试...'
                // 进入代码目录执行测试（请根据实际测试入口修改命令）
                dir("${WORK_DIR}") {
                    // 示例：执行meiguihua.py（需替换为你的实际测试入口文件）
                    bat "${PYTHON_PATH} meiguihua.py"
                    // 如果是pytest框架，替换为：
                    // bat "${PYTHON_PATH} -m pytest -v -s"
                }
                echo '自动化测试执行完成！'
            }
        }
    }
    // 后置操作（无论成功/失败都执行）
    post {
        success {
            echo '✅ 自动化测试构建成功！'
        }
        failure {
            echo '❌ 自动化测试构建失败！'
        }
        always {
            echo '构建流程结束，清理临时文件...'
            // 可选：清理临时文件（根据需要开启）
            // bat "if exist ${WORK_DIR} rmdir /s /q ${WORK_DIR}"
        }
    }
}
