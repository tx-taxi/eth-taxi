# Footer assets only. The root Dockerfile remains the normal full build.
FROM bpn8qiiwpue9znqhmhigwyrh:debc75e2527a6aca33258ff34d43aced95b4bb4f
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public eth 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER root
