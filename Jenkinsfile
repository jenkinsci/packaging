def jobProperties = [
  buildDiscarder(logRotator(numToKeepStr: '50', artifactNumToKeepStr: '5')),
  disableConcurrentBuilds(abortPrevious: true)
]

if (env.BRANCH_IS_PRIMARY) {
  jobProperties << pipelineTriggers([cron('@weekly')]) // Run at least weekly on the primary branch to assure we test recent releases
}

properties(jobProperties)

podTemplate(
  inheritFrom: 'jnlp-maven-21',
  workingDir: '/home/jenkins/agent',
  containers: [
    containerTemplate(name: 'jnlp', image: 'jenkinsciinfra/packaging:latest')
  ],
  envVars: [
      envVar(key: 'HOME', value: '/home/jenkins/agent/workspace'),
  ],
  yamlMergeStrategy: merge(),
  yaml: '''
apiVersion: v1
kind: Pod
spec:
  initContainers:
    - name: restore-maven-cache
      volumeMounts:
        - name: volume-1
          mountPath: /cache
          readOnly: true
        - name: volume-0
          mountPath: /home/jenkins/.m2
''',
) {
  nodeWithTimeout(POD_LABEL) {
    withEnv([
      "BUILDENV=${WORKSPACE}/env/test.mk",
      "BRANDING_DIR=${WORKSPACE}/branding",
      "BRAND=${WORKSPACE}/branding/jenkins.mk",
      "GPG_FILE=${WORKSPACE}/credentials/sandbox.gpg",
      "GPG_KEYNAME=Bogus Test",
      "GPG_PASSPHRASE=s3cr3t",
      "GPG_PASSPHRASE_FILE=${WORKSPACE}/credentials/test.gpg.password.txt",
      "HOME=/home/jenkins/agent/workspace",
      "WAR=${WORKSPACE}/jenkins.war",
      "MSI=${WORKSPACE}/jenkins.msi",
      "RELEASELINE=-experimental",
    ]) {
      stage('Preparation') {
        checkout scm
        sh './prep.sh'
        stash includes: 'jenkins.war', name: 'war'
      }

      def branches = [:]

      branches['Linux'] = {
        stage('Build') {
          sh 'make package && python3 -m pytest bin --junitxml target/junit.xml'
          junit 'target/junit.xml'
          def results = '*.war, target/debian/*.deb, target/rpm/*.rpm'
          stash includes: results, name: 'results'
          archiveArtifacts results
        }

        stage('Integration tests') {
          nodeWithTimeout('docker') {
            checkout scm
            unstash 'results'

            ansiColor('xterm') {
              sh '''
                  cat /proc/cpuinfo
                  cat /proc/meminfo
                  python3.14 -m venv venv
                  . venv/bin/activate
                  pip install -U pip wheel
                  pip install -r requirements.txt
                  ANSIBLE_FORCE_COLOR=true molecule test
                  ANSIBLE_FORCE_COLOR=true molecule test -s servlet
                  deactivate
              '''.stripIndent()
            }
          }
        }
      }

      branches['Windows'] = {
        nodeWithTimeout('windows-2025') {
          withEnv([
            "WAR=${WORKSPACE}/jenkins.war",
            "MSI=${WORKSPACE}/jenkins.msi",
          ]) {
            stage('Build') {
              checkout scm
              unstash 'war'

              powershell '''
              & ./make.ps1 msi -SuppressValidation $true
              if ($LASTEXITCODE -ne 0) {
                throw "MSI build failed with exit code $LASTEXITCODE"
              }
              $msis = @(Get-ChildItem -Filter 'jenkins-*.msi' -Recurse)
              Copy-Item -Path $msis[0].FullName -Destination './jenkins.msi'
              '''
              archiveArtifacts artifacts: 'jenkins.msi', fingerprint: true
            }
          }
        }
      }

      parallel branches
    }
  }
}

void nodeWithTimeout(String label, Closure body) {
  node(label) {
    timeout(time: 1, unit: 'HOURS') {
      body()
    }
  }
}
