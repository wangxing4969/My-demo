pipeline {
    agent any  // 使用任意可用的 Jenkins 节点
    tools {
        python 'Python 3.9'  // 对应全局工具配置的 Python 名称
    }
    environment {
        // 定义环境变量，可根据实际修改
        PROJECT_NAME = 'my_python_project'
        VENV_PATH = "${WORKSPACE}/venv"  // 虚拟环境路径
        REQUIREMENTS_FILE = 'requirements.txt'  // 依赖文件
        TEST_DIR = 'tests'  // 测试用例目录
        DEPLOY_DIR = '/opt/deploy/my_project'  // 部署目录（服务器上的路径）
    }
    stages {
        stage('拉取代码') {
            steps {
                echo '开始拉取 GitHub 代码...'
                // 拉取 GitHub 代码，credentialsId 填你配置的 GitHub 凭证 ID
                git url: 'https://github.com/你的用户名/你的项目名.git',
                    branch: 'main',  // 你的分支名
                    credentialsId: 'github-token'  // 替换为你的凭证 ID
            }
        }

        stage('安装依赖') {
            steps {
                echo '创建虚拟环境并安装依赖...'
                sh """
                    # 创建虚拟环境
                    python -m venv ${VENV_PATH}
                    # 激活虚拟环境并安装依赖
                    source ${VENV_PATH}/bin/activate
                    pip install --upgrade pip
                    pip install -r ${REQUIREMENTS_FILE}
                    # 安装测试工具（如果项目未在 requirements.txt 中声明）
                    pip install pytest
                """
            }
        }

        stage('运行自动化测试') {
            steps {
                echo '执行 Python 自动化测试...'
                sh """
                    source ${VENV_PATH}/bin/activate
                    # 运行 pytest 测试，生成测试报告（可选）
                    pytest ${TEST_DIR} -v --junitxml=test-results.xml
                """
            }
            post {
                // 测试失败则终止流程
                failure {
                    echo '测试失败，终止部署！'
                    error('自动化测试未通过')
                }
                success {
                    echo '所有测试用例执行成功！'
                }
            }
        }

        stage('部署项目') {
            steps {
                echo '开始部署项目到服务器...'
                sh """
                    # 创建部署目录（如果不存在）
                    mkdir -p ${DEPLOY_DIR}
                    # 复制项目文件到部署目录
                    cp -r ${WORKSPACE}/* ${DEPLOY_DIR}/
                    # 可选：重启服务（如果是 Web 项目，如 Flask/Django）
                    # systemctl restart my_python_service
                """
            }
        }
    }

    post {
        // 无论成功/失败，输出最终结果
        always {
            echo 'CI/CD 流程执行完成'
        }
        success {
            echo '项目部署成功！'
        }
        failure {
            echo 'CI/CD 流程失败，请检查日志！'
        }
    }
}
