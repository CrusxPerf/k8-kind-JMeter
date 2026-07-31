# JMeter image for running test plans in containers/Kubernetes.
# Downloads JMeter directly rather than relying on a host install, so the
# image is reproducible on any machine (including future GKE nodes).
FROM eclipse-temurin:17-jre-jammy

ARG JMETER_VERSION=5.6.3
ENV JMETER_HOME=/opt/apache-jmeter-${JMETER_VERSION}
ENV PATH=${JMETER_HOME}/bin:${PATH}

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && curl -fsSL "https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz" -o /tmp/jmeter.tgz \
    && tar -xzf /tmp/jmeter.tgz -C /opt \
    && rm /tmp/jmeter.tgz \
    && rm -rf /var/lib/apt/lists/*

# Test plans and results are mounted at run time, not baked into the image,
# so the same image works for any .jmx file (and later, K8s ConfigMaps).
WORKDIR /jmeter
RUN mkdir -p /jmeter/tests /jmeter/results

ENTRYPOINT ["jmeter"]
CMD ["--version"]
